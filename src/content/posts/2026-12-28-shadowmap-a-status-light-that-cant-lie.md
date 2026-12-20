---
title: "ShadowMap: A Status Light That Can't Lie"
description: "An Intelligence panel that lists ShadowMap's in-process models with active, baseline or off, where the status comes from the same code that builds each model. And the two things it still reports about the wrong process and the wrong version."
pubDate: 2026-12-28
tags: ["engineering", "go", "machine-learning", "shadowmap", "observability"]
---


# Six models and no way to tell

By the end of the ML epic (#213), ShadowMap had six models running inside its own processes: a finding prioritizer, a
selector that picks which nuclei templates to run, the typosquat scorer, the banner classifier, change-anomaly scoring
and semantic dedup. Every one of them is behind a feature flag. Every one except dedup can load a trained artifact
from disk, and falls back to a heuristic when the artifact is missing, stale or the wrong shape.

That fallback is the right design. A bad file should never stop a scan. But it also means that from the outside you
can't tell what's running. The flag is on, the logs said something at startup, and the model might be the trained
one or might be the heuristic it fell back to. The answer to "is the ML on?" was "check the logs on each box."

I wanted a page that answers it (#252), and I had one rule for it: it can't be marketing. A security buyer who opens
it should see exactly what's running, including "not much," and it shouldn't say "AI" anywhere that a heuristic is
doing the work.

# Three states, defined by what actually loaded

Each model reports one of three states:

```go
//	active   = flag on AND artifact loaded (running the trained model)
//	baseline = flag on but running the heuristic fallback (no/stale artifact)
//	off      = flag disabled
```

There's no "enabled." Enabled is a statement about config, and config can say yes while the artifact fails to load.
"Active" can only be true when a trained artifact has actually loaded. The panel shows it as green, baseline as amber,
off as grey, with a mode column that says "ML model" or "heuristic fallback" in words so nobody has to remember the
color legend.

Two models don't fit the pattern exactly, and the panel says so instead of rounding. Semantic dedup's model is
compiled into the binary and checked against a pinned hash at startup, so there's no file to go missing: it's active
or off, never baseline. The typosquat detector has a learned scorer in the codebase but nothing loads it yet, so it
always reports baseline. The heuristic is what's running, so baseline is the truthful answer.

# Status comes from the constructor

The easy way to build the endpoint would be a handler that reads the config and works out each status:
`if cfg.PrioritizerEnabled && cfg.PrioritizerModelPath != ""` and so on. That's a second copy of the decision, and
the first time someone changes the fallback logic in one place and not the other, the panel lies.

Instead, the functions that build each model report what they built (#264). Every `build*` function in the wiring
package returns the scorer *and* its status, decided in the same branch:

```go
if cfg.PrioritizerModelPath != "" {
	if p, err := prioritize.LoadFile(cfg.PrioritizerModelPath); err == nil {
		m.Status, m.Mode, m.ArtifactLoaded = intel.StatusActive, intel.ModeModel, true
		return p, m
	} else {
		log.Warn("prioritizer: model load failed, using heuristic baseline", ...)
	}
}
m.Status, m.Mode = intel.StatusBaseline, intel.ModeHeuristic
return prioritize.NewHeuristic(), m
```

`ArtifactLoaded` is set on the line where the load succeeded, so it can't be true for a load that failed. The
statuses go into a small read-only registry, and the handler just serves it. It doesn't import config and it doesn't
touch the database.

The endpoint requires a logged-in user but sits outside the per-org middleware. Model status isn't tenant data: it's
the same for every org, and it shouldn't need an org context to answer.

# An empty answer and a missing one look different

The web side has one more distinction that matters. "The endpoint returned no models" and "the endpoint didn't
answer" are different situations, and an empty table makes them look the same. The fetcher wraps the result with an
`available` flag, so a 404 or 500 renders "Intelligence status unavailable" and an empty list renders "No models
enabled." The first means go look at the API. The second is a real answer.

# What it still reports wrong

Writing this post, I followed the status from the registry back to where the models actually run, and the panel is
truthful about a process that doesn't run most of them.

**The API reports its own config, not the workers'.** `/v1/intelligence` is served by the API process, from the
registry the API built at startup. But the API does very little of the scoring. The prioritizer, anomaly scoring and
dedup run in the pipeline, and the pipeline mostly runs in the harvester and scanner; the API only runs it for
observations uploaded by the on-prem agent. The nuclei selector runs only on the scanner. Each of those is its own
process with its own environment and its own filesystem. The wiring builds every model on every node so
that "the Intelligence panel reports the full roster identically on every node," and that's true: each node reports
its *own* view, consistently. The API's view is the one that gets served.

In `docker-compose.yml` the three services already have different environment blocks. Set
`SHADOWMAP_PRIORITIZER_MODEL` on the scanner and not on the API, and the panel says off while the model is running.
Set it on both, with the file only shipped in the scanner image, and the panel says baseline. Ship the file in the API
image and not the scanner's, and the panel says active while every scanned finding is scored by the heuristic. That last case
is the one the rule was meant to prevent.

**"Version" is the file format, not the model.** Each model shows a version, and the PR described it as one that
"tracks retrains." It's each package's `ArtifactVersion` constant:

```go
const ArtifactVersion = 2 // internal/prioritize
```

That number changes when the encoding changes: a new feature, a different layout. The loader rejects an artifact with
the wrong one, which is exactly what it's for. But retraining on new data with the same encoding produces a different
model with the same version. Two prioritizers trained a month apart, with different weights and different behavior,
both show "v2." So the panel can tell you which format is loaded, not which model.

The fixes follow from both. For the first, the workers should report what they loaded, not the API: each worker
writes its registry to a small table at startup and on a heartbeat, keyed by node, and the API serves that, flagging
any node whose status disagrees with the others. For the second, the artifact should carry its own identity: a
training timestamp and a hash of the weights, shown next to the format version.

# Takeaways

- **Define "active" by what loaded, not what's configured.** A flag says what you asked for. Only the load result
  says what you got.
- **Let the constructor report status.** A handler that re-derives status from config is a second copy of the logic,
  and it will drift from the first.
- **Distinguish "nothing" from "no answer."** An empty list and a failed request need different screens.
- **Report status from the process that does the work.** In a multi-process system, the process that serves the
  dashboard is rarely the one running the thing on the dashboard.
- **A format version isn't a model version.** If two different models can show the same number, the number doesn't
  identify the model.
