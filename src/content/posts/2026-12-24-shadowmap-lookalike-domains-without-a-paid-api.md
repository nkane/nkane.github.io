---
title: "ShadowMap: Lookalike Domains Without a Paid API"
description: "Scoring typosquat domains locally with homoglyph folding, Damerau-Levenshtein distance and a few structural rules, sourcing candidates from certificate transparency, and the three places where the scorer's tests and the real candidate stream disagreed."
pubDate: 2026-12-24
tags: ["engineering", "security", "go", "shadowmap", "attack-surface"]
---


# The domains you don't own

Most of ShadowMap is about a customer's own attack surface: their subdomains, their open ports, their leaked
secrets. Typosquats are the exception. `acme-login.com` isn't the customer's asset, but it's aimed at their users, and
the first sign of a phishing campaign is often a certificate for a domain that looks almost right.

Commercial brand-protection feeds do this well and charge accordingly. I wanted something that runs inside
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

After folding, `g00gle` is `google` and `acrne` is `acme`. The `rn` → `m` entry is my favorite: in most fonts at most
sizes, `rn` and `m` are hard to tell apart, which is exactly why it's a classic.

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

Writing this post, I fed the scorer the kinds of inputs it actually gets in production instead of the ones in the
tests, and found three gaps.

**The candidate query can't find most of what the scorer detects.** The crt.sh search is `%acme%`: certificates whose
names *contain* the brand. That's right for `acme-login.com` and `acmee.com`. But look at the rest of the test cases:

| Candidate | Scorer says | Contains `acme`? |
|---|---|---|
| `acrne.com` | 0.95 | no |
| `acm.com` | 0.85 | no |
| `amce.com` | 0.85 | no |
| `acmee.com` | 0.85 | yes |
| `acme-login.com` | 0.75 | yes |

Homoglyph swaps, deletions and transpositions are by definition the domains that *don't* contain the brand string.
The scorer handles them, the tests prove it handles them, and the harvester never shows them to it. In production
this is an "embedded brand" detector with a much better scorer attached than it can use.

**`.co.uk` customers get nothing, silently.** The registrable label comes from a best-effort split:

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
`acme.co.uk` gets a brand of `co`, the length check returns early, and the typosquat source reports no error and no
findings. Every two-part public suffix (`co.uk`, `com.au`, `co.jp`) has the same problem.

The same split hides the other direction: scored against brand `acme.com`, the candidate `acme.co.uk` has label `co`
and scores 0.125. A ccTLD squat of a `.com` brand, one of the most common kinds, falls below the threshold.

**One squat, several findings.** Candidates are deduplicated by full certificate name, not by registrable domain. A
phishing kit that gets a certificate covering `acme-login.com`, `www.acme-login.com` and `mail.acme-login.com`
produces three findings for one domain. Not wrong, but noisy, and a noisy finding type is one people learn to skip.

# The fixes

None of these are hard, and they're all well-trodden:

- **Use the public suffix list.** `golang.org/x/net/publicsuffix` already knows that `co.uk` is a suffix. Its
  `EffectiveTLDPlusOne` gives the real registrable domain, which fixes the label, the `.co.uk` blind spot and the
  dedup key in one change.
- **Generate candidates instead of only searching for them.** The approach tools like dnstwist take: enumerate the
  permutations the scorer knows about (homoglyph swaps, single deletions, transpositions, TLD swaps), then check which
  of them exist, via DNS or a CT lookup per name. That's the input the scorer was designed for.
- **Test the harvester with the source's output, not the scorer's input.** The scorer tests were good tests of the
  wrong boundary.

# Takeaways

- **Explainable rules beat an untrained model.** A heuristic whose reasons appear in the finding is a better default
  than a model with nothing to learn from.
- **Certificate transparency is a free early-warning feed.** A phishing site needs a certificate before it needs
  victims.
- **Check that the candidate source can produce what the scorer detects.** A detector is only as good as the inputs
  that reach it.
- **Don't split domains on dots.** The public suffix list exists because "the second-to-last segment" is wrong for a
  large part of the world.
- **A source that returns nothing and no error is suspicious.** "No findings" and "didn't run" should look different.
