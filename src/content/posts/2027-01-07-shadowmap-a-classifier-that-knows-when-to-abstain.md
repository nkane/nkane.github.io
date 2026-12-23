---
title: "ShadowMap: A Classifier That Knows When to Abstain"
description: "When rule-based fingerprinting can't name the service behind an open port, ShadowMap used to say nothing. Now a small classifier gets a vote, but only above a confidence gate, never over a confident rule, and always marked as inferred. Plus the model file that loaded cleanly and then crashed mid-scan."
pubDate: 2027-01-07
tags: ["engineering", "security", "go", "shadowmap", "machine-learning"]
---

# The gap after fingerprinting

ShadowMap's active scan finds open ports and then asks [fingerprintx](https://github.com/praetorian-inc/fingerprintx)
what's listening. When the answer is on a short list, it's a finding: Redis, Memcached, MongoDB or Elasticsearch
reachable from the internet is critical, Postgres or MySQL or RDP is high, FTP and Telnet are medium. That table is
specific and reliable, which is kind of the whole point. Findings in ShadowMap lean hard toward precision over coverage.

The gap is everything fingerprintx can't name. A service on a non-standard port, a banner it doesn't have a plugin
for, a protocol it only half-recognizes. The old code did the conservative thing: no confident protocol, no finding.

That's safe; however, it misses things. A Redis on an odd port that answers with `-NOAUTH Authentication required` is
still a Redis on the internet, whether or not a rule matched it.

# Rules first, model only in the gap

The design constraint came before any model code: the classifier may only **add** signal. It's consulted when the
rule layer didn't produce a risky protocol, and its answer is accepted only when its label is in the risky table and
its confidence clears a gate (default 0.6):

```go
sev, risky := exposedServiceSeverity[proto]
if !risky {
	label, conf := e.classifyAmbiguous(o)
	if s, ok := exposedServiceSeverity[label]; ok && conf >= e.classifyGate {
		proto, sev, confidence, classified = label, s, conf, true
	} else {
		return nil // the rules-only outcome, unchanged
	}
}
```

A confident rule match never reaches the classifier, so it can't override or downgrade one. A low-confidence guess,
or a guess of something harmless, leaves the outcome exactly as it was. And if there's no banner and no version
string to look at, `classifyAmbiguous` returns nothing rather than guessing from the port number alone.

Any finding that came from the classifier is marked in its detail as `classified: true` with the
`classifier_confidence`, so the UI and anyone triaging can tell a rule match from an inference. An analyst should
never have to wonder whether a "critical: exposed Redis" came from a protocol handshake or a model.

The whole thing is behind `SHADOWMAP_BANNERCLASS_ENABLED`, off by default. With it off the classifier isn't wired at
all, and detection is identical to before.

# Two classifiers, one interface

There are two implementations behind a `Classifier` interface.

**`Signature`**, the baseline, is deliberately boring. Each label has a list of telling substrings: `redis_version`,
`-noauth` and `+pong` for Redis; `you know, for search` and `lucene_version` for Elasticsearch; `rfb 003` for VNC;
`ssh-2.0` and `openssh` for SSH. It counts hits per label and returns the best one, with confidence equal to that
label's share of all hits. No hits means it abstains, an empty label with zero confidence, so a banner it doesn't
recognize never produces a label. It needs no training, it's fully explainable, and it's always available.

**The model** is a multinomial logistic regression: banner and version tokens as presence features plus a one-hot
port, a weight matrix, a softmax. Training uses [gomlx](https://github.com/gomlx/gomlx) on its pure-Go backend:
cross-entropy loss, autodiff, gradient descent, deterministic. Serving doesn't use gomlx at all. It's a dot product
and a numerically stable softmax in plain Go, so the scan path never pulls in the ML framework.

The rule for the two is written in the package doc: **the baseline is the default, and the model has to beat it in an
offline evaluation to justify serving.** If a trained model can't do better than counting substrings, there's no
reason to have it.

Features, vectorization and the label vocabulary live in one place and are shared by training, evaluation and
serving, so the encoding can't drift between them. Drift between training and serving features is one of the most
common ways a model that tested well behaves strangely in production.

# The honest gap: no real training data

The PR says it plainly, and so will I: **the model has only been trained on synthetic data.** ShadowMap doesn't yet
store labeled banners, banners paired with a confirmed true service, so there's nothing real to train on. The tests
show the model separates clearly separable synthetic banners and beats the baseline on them, which shows the code is
correct, not that the model is useful.

So in production today, enabling the flag without a model artifact gets you the `Signature` baseline, and that's the
intended state. If the configured model file is missing or stale, the wiring falls back to the baseline instead of
disabling classification. The model path is built and tested so that when labeled data exists (from confirmed rule
matches, or analyst triage), training is a CLI command away, following the pattern the finding prioritizer already
uses.

I'd rather ship it that way, with the limitation stated, than either wait for data or pretend synthetic accuracy
means something.

# The artifact that loaded and then crashed

A trained model is a versioned JSON artifact: version, label vocabulary, feature vocabulary, weights, biases. `Load`
was written to reject anything that didn't match what the code expects: wrong version, wrong vocabulary, wrong
shape.

Except "shape" turned out to mean two of three dimensions. `Load` checked that the weight matrix had one row per
feature and that the bias vector had one entry per label. It didn't check that **each row** had one entry per label.
A corrupt or hand-edited artifact with the right number of rows but one short row loaded cleanly. Then, the first
time a scan hit an ambiguous banner, `Classify` indexed past the end of that row and panicked with
`index out of range`, in the middle of a scan.

The bad part isn't that a bad file fails. It's **when** it fails. Validation at boot exists so a broken artifact stops
the process before it does anything, where an operator sees it right after a deploy. This one passed boot and crashed
later, on a code path that only runs for certain inputs. Depending on the target, that could be minutes or days after
the deploy, in a job, far from anything that points at the model file.

The fix checks the third dimension:

```go
// Outer dims match; each weight row must also span the full label vocab, else
// a ragged (corrupt/crafted) artifact loads clean and panics mid-scan.
for i := range a.Weights {
	if len(a.Weights[i]) != len(labelVocab) {
		return nil, fmt.Errorf("bannerclass: artifact weight row %d width %d, want %d (retrain)",
			i, len(a.Weights[i]), len(labelVocab))
	}
}
```

with a regression test, `TestLoad_RejectsRaggedRows`: right version, right row count, right bias length, one short
row, and `Load` has to return an error rather than panic later. I confirmed the test fails on the old code before
calling it fixed.

JSON can't express "a matrix." It expresses a list of lists, and every list can be a different length. Any loader for
a matrix from JSON has to check every row, not just the first one or the count.

# The gap between the comment and the code

The code comment said the classifier is consulted when the protocol is "empty or unrecognized." What the code
actually checked was "not in the risky table." Those aren't the same: `http` is a protocol fingerprintx recognizes
confidently, and it isn't in the table, so an HTTP service with a banner reached the classifier. So did `dns`, `ntp`,
`imap` and every other benign protocol fingerprintx can name.

Sometimes that's exactly right. Elasticsearch speaks HTTP, and an open Elasticsearch on 9200 that fingerprintx labels
`http` is the textbook case this feature should catch. But it also meant a confident rule answer of "https" could be
relabeled `redis` or `rdp` by the classifier, which the rule "never override a confident rule" was meant to prevent.
The tests only covered confident *risky* matches, so nothing noticed.

The fix (PR #283) makes the exceptions explicit. There's now a table of protocols the classifier may refine,
and which labels it may refine them into:

```go
// classifierRefinements lists protocols fingerprintx can identify confidently
// but that may front a risky service, and the classifier labels allowed to
// refine each one (#282). Elasticsearch's REST API is plain HTTP, so an exposed
// Elasticsearch node is fingerprinted as http/https. Extending this table is a
// deliberate decision: each entry lets the classifier turn a confident benign
// rule answer into a finding.
var classifierRefinements = map[string]map[string]bool{
	"http":  {"elasticsearch": true},
	"https": {"elasticsearch": true},
}
```

If fingerprintx named no protocol, the classifier can propose any risky label, same as before. If it named `http` or
`https`, the only label that sticks is `elasticsearch`. If it named anything else, the classifier never runs. Adding a
new refinement is now a deliberate edit to that table, not a side effect of a protocol being missing from another
one.

Three tests pin it down: a confident `dns`/`ntp`/`imap` observation never reaches the classifier, `http` can still
become `elasticsearch`, and `https` relabeled to `redis`, `mysql` or `rdp` is rejected. The first and last fail on the
old code. The middle one passes on both, on purpose: it's the behavior I wanted to keep.

# Fin

The classifier itself was the least interesting part of this to me. What I care about more is the shape around it:
rules first, the model only where the rules are silent, a confidence gate, and a finding that says out loud when it
was inferred instead of observed. That, and finding out that a loader that only checks some of its dimensions just
moves the crash somewhere harder to debug.

If there is anything to take away from this, it's to let a model fill gaps instead of replacing rules, and only above
a gate. Mark inferred results as inferred, so an analyst always knows whether a finding came from a handshake or a
guess. Make the model beat a dumb baseline before you serve it, and be honest when you don't have the data to show
that yet. Write your exceptions down as data, because "anything not in table A" is really an allowlist nobody
reviewed. And validate everything at load time, so a bad artifact fails at deploy instead of whenever the wrong
input happens to show up.
