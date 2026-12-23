---
title: "ShadowMap: Grouping Findings With a Model in the Binary"
description: "The same exposed file on thirty subdomains is one problem, not thirty rows. ShadowMap now groups near-duplicate findings with a small sentence-embedding model compiled into the Go binary: no cgo, no network, no paid API. It only groups and never resolves anything, it's off by default, and the first follow-up fixed a cache that never went stale."
pubDate: 2027-01-03
tags: ["engineering", "security", "go", "shadowmap", "machine-learning"]
---

# Thirty rows, one problem

ShadowMap's findings are deduplicated by an exact key: finding type, asset, and a fingerprint of the identifying
details ([the diff engine post](/posts/2026-12-22-shadowmap-a-diff-engine-that-doesnt-cry-wolf/) covers how that key
went wrong once). The same issue on the same asset is one row, however many times you scan it.

That's the right rule for tracking state, and it still leaves a noisy dashboard. Real attack surfaces repeat themselves.
A misconfigured deploy template leaves the same exposed `/.git/config` on thirty subdomains: thirty assets, so thirty
findings. One detector might word it "Exposed Git repository metadata" and another "Publicly readable .git directory."
Every row is correct, and nobody on earth wants to triage the same root cause thirty times.

Exact keys can't fix this, because the rows aren't exactly the same. What's needed is "these mean the same thing,"
and that's what sentence embeddings are for.

# The constraint: no network, no API, no cgo

ShadowMap has a standing rule for its ML work: no paid LLM API, and nothing leaves the process. Findings describe
customers' weaknesses: leaked keys (redacted, but still), exposed admin panels, takeover candidates. Sending them off to a
third-party API to cluster them would be a pretty strange choice for a security product, and a per-finding API bill doesn't
fit a free tier either.

The other constraint is the build. ShadowMap is pure Go with `CGO_ENABLED=0`, which keeps the binaries static and the
containers trivial. Most ways of running an ONNX model from Go link against onnxruntime or XLA through cgo, so the
issue's first step was a spike: is there a CGO-free path at all? If not, the plan was to fall back to plain lexical
dedup rather than give up the static build.

There is. The model is **all-MiniLM-L6-v2**, a small sentence-embedding model, quantized to int8, run on gomlx's
pure-Go `simplego` backend, with a pure-Go tokenizer. `CGO_ENABLED=0 go list -deps` shows zero cgo files in the whole
build graph.

# The model is part of the binary

The model and tokenizer are `go:embed`ded into the binary, and their SHA-256 hashes are checked at init. There's no
download on first run, no model directory to mount, no version drift between machines. The binary you tested is the
model you serve.

That costs size, and the PR says how much: the `cmd/api` binary goes from 36.8 MB to 64.1 MB. For a server binary in a
container, about 26 MB is a fair price for not having a model-distribution problem.

Loading is lazy. The model is parsed behind a `sync.Once` the first time something actually needs an embedding, so a
node with the feature off never parses it. The `simplego` executor isn't safe for concurrent calls, so inference is
serialized behind a mutex. Throughput isn't the concern here: this runs after a scan, over one org's open findings.

# What gets embedded

Each finding becomes one string: its title followed by the scalar values from its detail JSON, with keys sorted so the
same finding always produces the same text:

```go
// clusterText: title + scalar detail values, keys sorted for determinism.
for _, k := range keys {
	switch v := detail[k].(type) {
	case string:
		b.WriteByte(' ')
		b.WriteString(v)
	case bool, float64:
		fmt.Fprintf(&b, " %v", v)
	}
}
```

Nested structures are skipped. The title and flat values carry the meaning, and nested evidence mostly adds noise.
The model tokenizes, runs the forward pass, mean-pools the token vectors and L2-normalizes, so cosine similarity
is just a dot product.

Vectors are cached in a new nullable `embedding` column on `findings`. A finding is embedded once, not on every scan.

# Clustering, and the threshold

With vectors in hand, clustering is deliberately simple: compare every pair of open findings in the org, and union
any two whose cosine similarity is at least the threshold. That's single-linkage clustering, implemented as a
union-find:

```go
for i := 0; i < n; i++ {
	for j := i + 1; j < n; j++ {
		if Cosine(vecs[i], vecs[j]) >= threshold {
			union(i, j)
		}
	}
}
```

It's O(n²) in open findings per org. For the size of a real org's open findings that's fine, and it's far easier to
reason about than an approximate nearest-neighbor index. Groups come out ordered and deterministic, so cluster IDs
stay stable across runs. Each group's ID is its oldest finding's ID.

The threshold is the whole game. In the spike, a paraphrased pair scored **0.846** and an unrelated pair **0.105**,
which is a clean separation. The shipped default is **0.65**, chosen to be conservative. Single-linkage chains: if A is
close to B and B is close to C, A and C end up grouped even if they aren't close to each other. A low threshold lets
one generic finding bridge two unrelated groups. Erring high means some true duplicates stay separate, which costs a
little noise, while erring low merges different problems, which hides one.

The follow-up PR pinned that default with boundary tests: a pair at about 0.545 cosine (roughly 57°) must **not**
group at the default, and a pair just above it (about 0.656, roughly 49°) **must**. Those tests read the shipped
constant, so changing the default means changing a test on purpose.

# Grouping only, never resolving

The most important design choice is what the feature isn't allowed to do. Clustering writes a `cluster_id` and
nothing else. It never changes a finding's status, never auto-resolves a "duplicate," never hides a finding from the
API. The dashboard collapses a group into one representative row with a count badge and an expander; every member is
one click away.

That's because the model will sometimes be wrong. A clustering mistake that only affects display is a UI annoyance.
One that resolved a finding would mean a real exposure marked as handled because a model thought its text looked like
another one's. The diff engine post made the same point about exact dedup: in a security tool, merging too
aggressively is the worse error, because nothing looks wrong afterwards.

Two more rails:

- **Off by default.** `SHADOWMAP_DEDUP_ENABLED` defaults to false, and with it off the embedder is `nil` and the
  findings view is identical to before. A test checks exactly that: flag off, `ClusterID` is nil and `ClusterSize`
  is 1 for every row.
- **Fails open.** An embedding or model error is logged, and the findings stay ungrouped. Clustering can't break a scan.

# The cache that never went stale

Caching embeddings raised the usual question: when is a cached vector wrong? When the text it was computed from
changes. The first version never checked. Findings are upserted on every scan, and if a finding's title or detail
changed (a detector wording tweak, new detail fields), the old vector stayed, and clustering grouped on text the
finding no longer had.

The fix is in the upsert itself:

```sql
ON CONFLICT ... DO UPDATE SET
    embedding = CASE WHEN findings.title  IS DISTINCT FROM EXCLUDED.title
                       OR findings.detail IS DISTINCT FROM EXCLUDED.detail
                     THEN NULL ELSE findings.embedding END,
```

If the text changed, the vector goes to NULL, and the next clustering pass re-embeds it, since "missing vector" was
already the re-embed trigger. If the text didn't change, the vector stays, so steady-state scans don't redo work. `IS
DISTINCT FROM` instead of `<>` because `<>` against NULL is NULL, not true. A DB-backed test covers both paths: a
re-upsert with changed text clears the vector; an identical one keeps it.

The same follow-up removed two dead `case int, int64` branches from `clusterText`. pgx decodes JSON numbers as
`float64`, so they could never match, and dead type switches tend to suggest data shapes that don't exist.

# Fin

I went into this expecting the model to be the hard part, and it really wasn't. The constraints did most of the
deciding before I wrote any feature code, and the bug I'm writing about at the end was a cache, not anything to do
with embeddings.

If there is anything to take away from this, it's to check your constraints before you pick a model; "pure Go, no
cgo, no network" ruled out most of the field, which is exactly why the spike came first. If you can afford the size,
ship the model in the binary, since one hash-checked artifact means there's nothing to distribute. Limit what the
model's output can affect, so a wrong grouping costs someone a click instead of hiding an exposure. And give every
cache an invalidation rule from day one. Mine didn't have one, and the fix ended up being three lines of SQL.
