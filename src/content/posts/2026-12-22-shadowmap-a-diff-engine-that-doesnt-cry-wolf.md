---
title: "ShadowMap: A Diff Engine That Doesn't Cry Wolf"
description: "Change detection is the useful part of an attack surface tool, and naive diffing makes it useless: every flaky DNS miss reads as an asset gone. Stable identities, curated material attributes, baseline silence, N-of-M disappearance, and a dedup bug that collapsed two leaked secrets into one."
pubDate: 2026-12-22
tags: ["engineering", "security", "go", "shadowmap", "attack-surface"]
---


# Change is the product

The [previous post](/posts/2026-12-21-shadowmap-prove-you-own-it-before-i-scan-it/) was about what ShadowMap is
allowed to scan. This one is about what it says afterwards, which honestly is the part I find more fun to think
about.

Here's the thing: an attack surface inventory is useful exactly once. The second time you read it, you're squinting
at a list of 400 subdomains looking for the one that's new. What people actually want from a tool like this is the diff: a staging host that
just appeared, a subdomain whose CNAME now points at a deprovisioned Heroku app, port 9200 open where it wasn't
yesterday. A good change feed is the reason to keep paying for monitoring after the first report.

It's also where these tools usually fall apart. Diff two scans naively and you get a feed full of noise, and a feed
full of noise gets muted (which is the polite way of saying nobody reads it ever again). The design is written down in ShadowMap's ADR 0004, and it comes down to five rules.

# Match on identity, not on rows

Every scan writes observation rows with fresh IDs. Diff by row and every rescan looks like total churn: 400 assets
disappeared, 400 appeared.

So the engine never sees row IDs. Assets are matched on `(kind, identity_key)`: the kind is `subdomain` or `service`,
and the identity key is something that means the same thing next week, like the normalized hostname, or
`host:port/proto` for a service. Internally the map key is just the two joined with a NUL byte:

```go
func key(kind, id string) string { return kind + "\x00" + id }
```

The engine itself is pure. It takes the known inventory and the fresh observations and returns a list of changes. It
never touches the database, so the interesting logic is tested with plain maps, and a separate integration test runs
the persist → diff → save flow against real Postgres.

# Only material attributes produce events

A subdomain observation carries a pile of attributes: HTTP status, title, server header, TLS details, response time,
technology fingerprints. Most of them change constantly and mean nothing. A page title with a date in it changes
daily. Response time changes every scan.

So there's a curated allow-list of attributes that are worth an event, per asset kind:

```go
var materialAttributes = map[string]map[string]bool{
	models.AssetSubdomain: {
		"http_status": true,
		"http_live":   true,
		"webserver":   true,
		"scheme":      true,
		"cname":       true, // dangling CNAME drives takeover detection
	},
	models.AssetService: {
		"port": true,
	},
}
```

Anything not on the list is stored but never generates an event. The ADR states the cost: the list has to be extended
deliberately as detections grow. I'd argue that's a feature, not a cost. Adding an attribute to the change feed should be a decision, not
a side effect of a scanner starting to report a new field.

One more detail: an attribute only counts as changed if it's **present** in the fresh observation. If this scan's
probe didn't report `webserver` at all, that's missing data, not a change to "no webserver."

# Severity per change

Not every change is equal, so each one carries its own severity:

- A subdomain's `cname` changing is **high**. A CNAME that starts pointing at an unclaimed SaaS endpoint is how
  subdomain takeovers start.
- `http_live` going from false to true is **medium**: something that wasn't serving is now exposed. True to false is
  **low**.
- A brand-new subdomain or service is **medium**.
- Everything else is **info**.

Alerting keys off severity, so the feed can show everything while notifications only go out for what matters.

# Baseline silence

The first scan of a new org finds everything for the first time. Report each one as "appeared" and the first thing a
new customer sees is 400 medium-severity alerts about assets they've had for years.

So the first scan is the baseline. The pipeline checks whether the org has ever recorded an asset and, if not, runs
the engine with `Baseline: true`, which records the inventory and emits no "appeared" events, because an inventory
isn't a change.

# Disappearance needs a second opinion

This is the rule that does the most work. DNS resolvers time out. A web server drops a probe during a deploy. A
subdomain enumeration source has a bad day and returns half its usual results. Any single scan misses things that
are still there.

If one miss counted as "gone," every flaky resolver would page someone, and then page them again for "appeared"
when it came back. So disappearance uses N-of-M confirmation: an asset has to be absent for **N consecutive scans**
(default 2) before `asset_disappeared` fires.

```go
newStreak := ka.MissStreak + 1
if newStreak >= e.opts.DisappearAfter {
	// emit asset_disappeared
} else {
	// record the streak only; Event.Kind empty => nothing emitted
}
```

The miss streak is stored on the asset, in `attributes._miss_streak`, which saved adding a column. Seeing the asset
again resets it to zero as part of the same upsert that bumps `last_seen`, so one blip followed by a recovery
produces no events at all.

# The bug that went the other way

Most of this post is about suppressing false alarms. The worst bug in this area so far did the opposite: it hid a real
finding.

Findings (the "this is a problem" layer on top of change events: takeovers, exposed `.env` files, leaked secrets)
are deduplicated so that rescanning the same issue updates one row instead of creating a new one every scan. The dedup
key is a hash of the finding type, the asset, and a fingerprint of the finding's identifying details. The first
version of the fingerprint was:

```go
for _, k := range []string{"path", "panel", "cname", "rule", "file", ...} {
	if v, ok := d[k]; ok {
		return k + "=" + fmt.Sprint(v)
	}
}
```

It returned the **first** identifying key it found. For a takeover (one `cname`) or an exposed file (one `path`)
that's fine. For a leaked secret, the detail has a `rule` (say, `aws-key`) *and* a `file`. Two AWS keys on the same
host, one in `.env` and one in `config.json`, both fingerprinted as `rule=aws-key`, got the same dedup key, and the
second one was silently merged into the first. The dashboard said one leaked key when there were two.

I found it while writing the dedup tests, specifically the "distinct identifying detail produces distinct findings"
case, which failed. The fix folds **every** identifying field, in a fixed order, into the fingerprint, while still
leaving out volatile evidence like the masked secret preview:

```go
var parts []string
for _, k := range []string{"path", "panel", "cname", "rule", "file", "bundle", "protocol"} {
	if v, ok := d[k]; ok {
		parts = append(parts, k+"="+fmt.Sprint(v))
	}
}
return strings.Join(parts, "|")
```

Leaving out volatile fields is the other half. Hash the whole detail, preview included, and the dedup key changes
whenever the evidence does, which brings back the duplicate rows the dedup was supposed to prevent. The key has to
include everything that identifies the finding and nothing that merely describes it.

# The wolf I missed

It took writing this post for me to notice this one. I went looking for a test of what happens **after** an asset is
confirmed gone, and there wasn't one. Cue the oh no moment, because sure enough, that's where the bug was. The engine emitted `asset_disappeared` whenever the streak was at or above N, and
nothing marked the asset as gone afterwards, so it stayed in the known inventory. Scan three: streak 3,
`asset_disappeared` again. Scan four: again. A dead subdomain got reported as disappearing on every scan for as long
as it stayed dead.

A four-scan run against the engine confirmed it: no event on the first miss, then `asset_disappeared` on the second,
third and fourth. It was severity low, so it didn't page anyone, but it was exactly the kind of repeated noise this
engine exists to prevent. The return was broken too: if a confirmed-gone asset came back, its streak quietly reset
to zero and nothing was emitted. The feed said it had disappeared and never said it was back.

The fix fires on the transition instead of the level:

```go
if newStreak == e.opts.DisappearAfter {
	// emit asset_disappeared, once
}
```

Later misses keep counting the streak but emit nothing. A re-seen asset whose streak had reached N now emits
`asset_appeared`, so a disappearance and a return each show up once. Assets already stored with a streak past N
just go quiet on their next miss, with no migration needed.

The other option was to soft-delete the asset when the event fires; the `deleted_at` column is already there. I
didn't, because the findings list and the dashboard filter out deleted assets, so it would also have hidden open
findings on a subdomain that had gone away. Whether a finding on a dead asset should stay visible is a product
question, and it shouldn't get answered as a side effect of a diff fix.

The new tests run past N: five consecutive misses have to produce events `[0, 1, 0, 0, 0]` with the streak still
counting, an asset already at streak 7 has to stay silent, and a return above N has to emit exactly one
`asset_appeared`. The database scenario test now continues past confirmation too. The three tests that cover the bug
fail on the old engine.

# Fin

It's a little funny that a post about not crying wolf ended with me finding the engine crying wolf on every scan for
a dead subdomain. That stung a little; however, it's exactly the kind of bug that only shows up when you sit down
and walk through the whole thing end to end, so I'll take it.

If there is anything to take away from this, it's to decide what counts as a change before writing the diff.
Identity, materiality and confirmation are product decisions, and the code that implements them ends up short. Keep
the engine pure, since no database in the engine meant every rule above got a plain unit test while the database
wiring got its own integration test. Treat dedup errors in both directions as bugs: too loose spams duplicate rows,
too tight hides real findings, and the second is worse because nothing looks wrong. Test the state after the event,
not just the event; "fires on the second miss" was tested, "stops firing after that" wasn't, and that's where the
bug was. And edge-trigger your events while you level-track your state. The streak is a level and keeps counting,
and the event is the edge where it crosses N, which should fire exactly once.
