---
title: "ShadowMap: Prove You Own It Before I Scan It"
description: "ShadowMap is an external attack surface scanner I'm building on my own. Active scanning a domain you don't own is abusive and likely illegal, so the authorization check lives in the data layer and is enforced twice: before an active scan is queued, and again inside the scanner."
pubDate: 2026-12-21
tags: ["engineering", "security", "go", "shadowmap", "attack-surface"]
---


# The tool can hurt people

Here's the uncomfortable thing about building a security scanner: the exact same tool that helps you find your own
exposed stuff will happily find everyone else's too. Before I wrote much of anything else, I wanted to settle who
ShadowMap is allowed to point itself at, because getting that wrong isn't a bug you patch later.

ShadowMap is an external attack surface scanner I'm building on my own. You give it a domain; it finds the
subdomains, the live web servers, the open ports, the dangling CNAMEs and the exposed files that anyone on the
internet could find, and it tells you when any of that changes. The code isn't public, so this post quotes the parts
that matter.

There are two kinds of scanning in it, and they're pretty different, both legally and ethically.

**Passive harvest** only reads public data: certificate transparency logs, public DNS, data other services have
already published. Nothing touches the target's infrastructure. Anyone can do this for any domain, and the free scan
is built on it.

**Active scanning** sends traffic to the target: subdomain enumeration, HTTP probing of every host, port scans,
template-based vulnerability checks. Done to a domain you don't own, that's at best abusive and at worst illegal,
depending on where you are. A scanner that will do it for anyone who types in a domain is an attack tool with a
signup page.

So the rule is simple: **no active probe touches a domain until the customer has proven they control it.** The
interesting part is where that rule lives.

# Prove it with DNS

When you add a domain, ShadowMap generates a random token (16 bytes from `crypto/rand`, hex-encoded) and asks you to
publish a TXT record:

```
_shadowmap.example.com.  TXT  "shadowmap-verification=3f9c..."
```

The record goes on a dedicated `_shadowmap` label, not the apex, because the apex TXT set is already crowded (SPF,
other vendors' verification tokens) and editing it is how people break their email. DNS also works before a site
serves anything, which rules out the other common approach, a file under `/.well-known/`: that needs a running web
server, and a lot of what an attack surface tool should find is the stuff that isn't meant to be running.

Verification is a TXT lookup and an exact string match:

```go
records, err := v.resolver.LookupTXT(ctx, v.RecordName(fqdn))
if err != nil {
	if dnsErr, ok := err.(*net.DNSError); ok && (dnsErr.IsNotFound || dnsErr.IsTimeout) {
		return false, nil // record not published yet
	}
	return false, fmt.Errorf("auth: lookup TXT %s: %w", fqdn, err)
}
for _, r := range records {
	if strings.TrimSpace(r) == want {
		return true, nil
	}
}
return false, nil
```

The error handling separates two cases. NXDOMAIN or a timeout means "not there yet", which is normal for the first few
minutes after someone edits their DNS, so the API answers `verified: false` with a hint about propagation. Any other
error is a real failure and comes back as a 500. Either way, an error never counts as verified. The resolver is an
interface, so tests inject a fake instead of depending on real DNS.

# The gate is a column, not a check

The decision I care most about here is the first line of the architecture decision record for this gate (ADR 0007): the proof must be enforced **at the data layer,
not by endpoint convention**.

The endpoint-convention version is easy to picture. Every handler that can start an active scan checks
`isVerified(domain)` first. It works until somebody, probably me at 1 a.m., adds a "re-scan now" button, a scheduled
rescan, a bulk import, or an admin tool, and forgets the check. One missed `if` turns the product into the attack
tool described above.

So the authorization is a fact stored in the database: `domains.verified_at`, a nullable timestamp. The only code that
sets it runs after a successful lookup:

```go
// MarkDomainVerified sets verified_at = now() — the active-scan authorization gate.
UPDATE domains SET verified_at = now() WHERE id = $1 AND verified_at IS NULL
```

`AND verified_at IS NULL` makes re-verifying a no-op that keeps the original timestamp. The update runs inside
`db.WithOrg`, the same per-tenant transaction every tenant write goes through, so Postgres row-level security limits
it to the caller's own org's domains. On the model it's one method:

```go
func (d Domain) Verified() bool { return d.VerifiedAt != nil }
```

# Checked twice

Scans in ShadowMap are jobs on a Postgres-backed queue, and the workers are split by role: a harvester node runs
passive harvest and report delivery, and a dedicated scanner VPS, the only machine with raw sockets and the
ProjectDiscovery tools, runs active scans and nothing else. The gate is checked at both ends of that hand-off.

**Before enqueueing.** Every scan starts as a passive harvest. When the harvest finishes, its handler reloads the
domain from the store and decides what comes next:

```go
if d.Verified() {
	// Verified: the active scan follows and report delivery happens at its end.
	h.Queue.Enqueue(ctx, queue.KindActiveScan, a)
} else {
	// Unverified: the passive harvest IS the free scan — deliver its report now.
	h.Queue.Enqueue(ctx, queue.KindDeliverReport, a)
}
```

An unverified domain still gets something useful, a report built from public data, which is the free scan. It just
never gets an `active_scan` job.

**Inside the scanner.** The active scan handler doesn't trust that the job should exist. It loads the domain again and
refuses:

```go
if !d.Verified() {
	return fmt.Errorf("active: domain %s not verified — refusing to scan", a.Domain)
}
```

That check looks redundant, and it's supposed to. Jobs can be enqueued by code paths that don't exist yet. A job can sit
in the queue while the domain row changes underneath it. Someone with database access can insert a job row by hand.
The scanner is the component that actually sends packets, so it is the last place the rule can be enforced, and it
checks the column itself. The job's arguments say which domain to scan; the store says whether it may be scanned.

That check returns an error rather than silently skipping, on purpose. A mis-enqueued active scan is a bug, and it
should show up in the logs as a failed job, not disappear.

# The bug in front of the gate

The first real bug in this flow wasn't in the gate. It was in the input. People paste URLs, not hostnames. Someone
added `https://nkane.dev`, ShadowMap stored it as typed, and the verification instructions told them to publish a TXT
record at:

```
_shadowmap.https://nkane.dev
```

That isn't a valid DNS name, so verification could never succeed. It failed closed, which is the right direction to
fail, but it still left a customer stuck on onboarding. The fix normalizes input on add: lowercase, pull the host out
of a pasted URL, drop any path, query, fragment or port, trim dots, then validate against a hostname regex and reject
anything that doesn't match. Validating on the way in is cheaper than getting a bad value out of the database later.

# What isn't handled yet

**Verification is permanent.** `verified_at` is set once and never cleared. If a customer lets a domain lapse and
someone else registers it, ShadowMap would keep actively scanning the new owner's infrastructure. Periodic
re-verification (re-check the TXT record before each active run, or on a schedule, and clear the stamp when it's
gone) is the obvious fix, and the column-based design makes it cheap: one more writer of `verified_at`, and every
reader already does the right thing.

**The apex covers everything under it.** Verifying `example.com` authorizes scanning whatever subdomains enumeration
turns up, including a `shop.example.com` that's actually a CNAME to a third-party SaaS. Probing the hostname is
normal attack surface work; hammering the third party's infrastructure behind it isn't. Right now the only thing
standing between those two is a conservative scan profile, and I'd like a rule there instead.

# Fin

None of the code in this post is very big: a TXT lookup, a nullable timestamp, and two `if` statements. What I was
happiest with is where those pieces ended up, because that placement is what keeps the rule true when I'm tired and
adding the next feature. The two gaps above are real, though, and I'd rather write them down here than pretend the
gate is finished.

If there is anything to take away from this, it's to put authorization somewhere every path has to go through it. A
column checked by the component that actually does the dangerous thing beats a convention every caller has to
remember. Check at the boundary that acts, too; the enqueue check keeps work out of the queue, but the scanner's own
check is the one that really prevents the scan. And fail closed, then say so: a lookup error means "not verified,"
and a mis-enqueued active scan should be a logged error, not a quiet no-op.
