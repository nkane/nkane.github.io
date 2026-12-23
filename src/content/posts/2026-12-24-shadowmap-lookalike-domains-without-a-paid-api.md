---
title: "ShadowMap: Lookalike Domains Without a Paid API"
description: "Scoring typosquat domains locally with homoglyph folding, Damerau-Levenshtein distance and a few structural rules, sourcing candidates from certificate transparency, the three places where the scorer's tests and the real candidate stream disagreed, and how I closed them."
pubDate: 2026-12-24
tags: ["engineering", "security", "go", "shadowmap", "attack-surface"]
---


# The domains you don't own

I've always found typosquatting kind of fascinating, in the same way a good magic trick is fascinating. Someone
registers a domain that's one letter off from yours, gets a certificate for it, and waits for your users to not look
too closely. It's low effort, and it works way more often than anyone would like to admit.

Most of ShadowMap is about a customer's own attack surface: their subdomains, their open ports, their leaked
secrets. Typosquats are the exception. `acme-login.com` isn't the customer's asset, but it's aimed at their users, and
the first sign of a phishing campaign is often a certificate for a domain that looks almost right.

Commercial brand-protection feeds do this well, and they charge accordingly. I wanted something that runs inside
ShadowMap with no external API and no per-lookup cost (#221). That splits into two problems: deciding whether a
domain looks like the brand, and finding candidate domains to ask about.

# Scoring a lookalike

The default scorer is a heuristic, on purpose. An analyst looking at a "possible typosquat" finding should be able to
see why it fired, and a handful of readable rules gives them that.

First, fold the characters people swap to fool the eye:

```go
var homoglyphs = strings.NewReplacer(
	"0", "o", "1", "l", "3", "e", "4", "a", "5", "s", "7", "t", "8", "b",
	"$", "s", "@", "a", "|", "l", "rn", "m", "vv", "w",
)
```

After folding, `g00gle` is `google` and `acrne` is `acme`. The `rn` → `m` entry is my personal favorite. In most fonts
at most sizes, `rn` and `m` are really hard to tell apart, which is exactly why it's a classic. Go ahead and try it
with your own name sometime; it's a little unsettling.

Then compare the folded label against the brand's label with Damerau-Levenshtein distance, the edit distance that
counts an adjacent transposition (`amce`) as one edit instead of two. The score falls out of a few rules:

| Signal | Score |
|---|---|
| Identical after homoglyph folding | 0.95 |
| 1 edit from the brand | 0.85 |
| Same label, different TLD (`acme.co`) | at least 0.80 |
| Brand embedded with added text (`acme-login`) | at least 0.75 |
| 2 edits from the brand | 0.70 |
| Further away | decays with distance |

Anything at 0.7 or above becomes a finding, with severity from the score and the reasons attached, so the evidence
says something like `["1 edit from brand", "homoglyph substitution"]` instead of a bare number. The exact brand
domain scores zero; it isn't a squat of itself.

There's also a small learned scorer, a logistic model over pair features built with gomlx, behind the same
`Scorer` interface. It's not the default. It can be swapped in once there's labeled data to train it on, and until
then the heuristic is both the default and the fallback. The same reasoning as the banner classifier: don't ship a
model you can't show beats the rules.

# Finding candidates

A scorer needs inputs. The harvester gets them from certificate transparency: every publicly trusted TLS certificate
is logged, and crt.sh lets you search those logs. A phishing site that wants a padlock needs a certificate, and that
certificate is public before the first email goes out.

```go
q := url.Values{}
q.Set("q", "%"+brand+"%") // any cert whose name contains the brand token
q.Set("output", "json")
```

Every name on every matching certificate becomes a candidate, minus wildcards, minus the customer's own domain and
its subdomains. Each candidate is scored and the high-confidence ones become `typosquat` findings.

The unit tests cover the rules: `acrne.com` is flagged as a homoglyph, `acme.co` as a TLD swap, `acme-login.com` as
embedded, `acmee.com` as one edit away, and the brand itself and unrelated domains are ignored. All green.

# Where the tests and the stream disagree

Writing this post, I fed the scorer the kinds of inputs it actually got in production instead of the ones in the
tests, and found three gaps.

**The candidate query couldn't find most of what the scorer detects.** The crt.sh search is `%acme%`: certificates whose
names *contain* the brand. That's right for `acme-login.com` and `acmee.com`. But look at the rest of the test cases:

| Candidate | Scorer says | Contains `acme`? |
|---|---|---|
| `acrne.com` | 0.95 | no |
| `acm.com` | 0.85 | no |
| `amce.com` | 0.85 | no |
| `acmee.com` | 0.85 | yes |
| `acme-login.com` | 0.75 | yes |

Homoglyph swaps, deletions and transpositions are by definition the domains that *don't* contain the brand string.
The scorer handled them, the tests proved that it handled them, and the harvester never once showed them to it. So in
production, it was really just an "embedded brand" detector with a much better scorer bolted on than it could ever
use. Talk about building a race car and only driving it to the mailbox.

**`.co.uk` customers got nothing, silently.** The registrable label came from a best-effort split:

```go
// "www.acme-login.com" → "acme-login"; "acme.co.uk" → "acme".
func Label(domain string) string {
	...
	parts := strings.Split(d, ".")
	if len(parts) >= 2 {
		return parts[len(parts)-2]
	}
```

Second-to-last segment. For `acme.co.uk` that's `co`, not `acme`, despite what the comment says. And the harvester
skips any brand shorter than three characters, because a two-letter brand matches half the internet. So a customer on
`acme.co.uk` got a brand of `co`, the length check returned early, and the typosquat source reported no error and no
findings. Every two-part public suffix (`co.uk`, `com.au`, `co.jp`) had the same problem.

The same split hid the other direction: scored against brand `acme.com`, the candidate `acme.co.uk` had label `co`
and scored 0.125. A ccTLD squat of a `.com` brand, one of the most common kinds, falls below the threshold.

**One squat, several findings.** Candidates were deduplicated by full certificate name, not by registrable domain. A
phishing kit that got a certificate covering `acme-login.com`, `www.acme-login.com` and `mail.acme-login.com`
produced three findings for one domain. It's not wrong, but it is noisy, and in my experience a noisy finding type is one people eventually learn to skip.

# The fixes

None of these were hard to fix, and they're all pretty well-trodden ground. They shipped together (PR #285).

**Use the public suffix list.** `golang.org/x/net/publicsuffix` already knows that `co.uk` is a suffix, so the label
is now the registrable domain minus its suffix:

```go
func Label(domain string) string {
	r := Registrable(domain) // publicsuffix.EffectiveTLDPlusOne
	if suffix, _ := publicsuffix.PublicSuffix(r); suffix != "" && suffix != r {
		if l := strings.TrimSuffix(r, "."+suffix); l != "" && l != r {
			return l
		}
	}
	...
}
```

`acme.co.uk` is `acme` now, so `.co.uk` customers get scanned, and `acme.co.uk` scored against `acme.com` comes out
at 0.95 instead of 0.125. The same `Registrable` function decides what counts as the customer's own site, so
`www.acme.co.uk` is filtered out as theirs rather than reported as a squat.

**Generate candidates instead of only searching for them.** This is the approach tools like dnstwist take. A new
`Permutations` function enumerates the domains the scorer knows how to detect: reverse homoglyphs (`o` to `0`, `m` to
`rn`, `w` to `vv`, and so on), single deletions, doubled letters, adjacent transpositions, and the brand label under a
short list of other suffixes (`.net`, `.co`, `.io`, `.co.uk`, `.com.au` and a few more). For `acme.com` that's 26
names.

The reverse-homoglyph table is the scorer's folding table run backwards, minus the characters DNS doesn't allow (`$`,
`@`, `|`). That's deliberate: every substitution the generator makes is one the scorer undoes, so the two can't drift
apart again.

Each permutation gets an NS lookup, 16 at a time with a 3-second timeout each, alongside the crt.sh search. A name
with nameservers is registered; a name without them is someone else's future problem and not a finding yet. NS is the
right record to check because a parked squat often has nameservers long before it has an A record or a certificate.

**Deduplicate by registrable domain.** Certificate names and DNS hits are merged on `Registrable`, so the three-name
certificate is one `acme-login.com` finding with `cert_names` listing what was on the certificate (up to ten). Each
finding also records `discovered_via`, either `ct_logs` or `dns_permutation`, so an analyst can tell a squat with a
live certificate from one that's only registered.

**Fail partially, not silently.** If crt.sh is down, which happens, the source still returns whatever the permutation
lookups found and reports the CT error next to it. A partial answer with an error attached beats an empty one.

The new tests start where the old ones should have: `Label("acme.co.uk")` is `acme`, the permutations for `acme.com`
include `acrne.com`, `acm.com` and `amce.com` and never `acme.com` itself, and the harvester tests run it against a fake resolver and a fake
CT feed: only registered permutations become findings, a multi-name certificate becomes one finding, a `.co.uk` brand
gets scanned, and a CT outage still returns the DNS hits.

# Fin

The thing that stuck with me from this one is how green the tests were the whole time. Every rule in the scorer was
tested and working; however, the stream of candidates feeding it could only ever produce the easiest kind of
squat. The detector was only as good as the inputs that actually reached it, and nobody had checked that.

If there is anything to take away from this, it's to check that your candidate source can actually produce what your
scorer detects. Explainable rules are a better default than a model with nothing to learn from, and certificate
transparency is a fantastic free early-warning feed, since a phishing site needs a certificate before it needs
victims. Please don't split domains on dots; the public suffix list exists because "the second-to-last segment" is
wrong for a large chunk of the world. And if a source returns nothing and no error, be suspicious of it. "No
findings" and "didn't run" should never look the same.
