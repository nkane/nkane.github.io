---
title: "ShadowMap: A Status Light That Can't Lie"
description: "An Intelligence panel that lists ShadowMap's in-process models with active, baseline or off, where the status comes from the same code that builds each model. And how it went from reporting the wrong process and the wrong version to reporting the right ones."
pubDate: 2026-12-28
tags: ["engineering", "go", "machine-learning", "shadowmap", "observability"]
---


# Six models and no way to tell

There's one question anyone evaluating an "AI" feature eventually asks: "Okay, but is the AI actually on?" For an
embarrassingly long time, ShadowMap's honest answer was "let me go check the logs."

By the end of the ML epic (#213), ShadowMap had six models running inside its own processes: a finding prioritizer, a
selector that picks which nuclei templates to run, the typosquat scorer, the banner classifier, change-anomaly scoring
and semantic dedup. Every one of them is behind a feature flag. Every one except dedup can load a trained artifact
from disk, and falls back to a heuristic when the artifact is missing, stale or the wrong shape.

That fallback is the right design, since a bad file should never stop a scan; however, it also means that from the outside you
can't tell what's running. The flag is on, the logs said something at startup, and the model might be the trained
one or might be the heuristic it fell back to. The answer to "is the ML on?" was "check the logs on each box."

I wanted a page that answers it (#252), and I had one rule for it: it can't turn into marketing. A security buyer who opens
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
`if cfg.PrioritizerEnabled && cfg.PrioritizerModelPath != ""` and so on. That's a second copy of the same decision, and
the first time someone changes the fallback logic in one place and forgets the other, the panel starts lying to you.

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
enabled." The first one means something is broken and you should go look at the API, while the second one is a real answer.

# What it reported wrong

Writing this post, I followed the status from the registry back to where the models actually run, and the panel was
truthful about a process that doesn't run most of them.

**The API reported its own config, not the workers'.** `/v1/intelligence` was served by the API process, from the
registry the API built at startup. But the API does very little of the scoring. The prioritizer, anomaly scoring and
dedup run in the pipeline, and the pipeline mostly runs in the harvester and scanner; the API only runs it for
observations uploaded by the on-prem agent. The nuclei selector runs only on the scanner. Each of those is its own
process with its own environment and its own filesystem. The wiring built every model on every node so that "the
Intelligence panel reports the full roster identically on every node," and that was true: each node reported its
*own* view, consistently. The API's view was the one that got served.

In `docker-compose.yml` the three services already have different environment blocks. Set
`SHADOWMAP_PRIORITIZER_MODEL` on the scanner and not on the API, and the panel said off while the model was running.
Set it on both, with the file only shipped in the scanner image, and the panel said baseline. Ship the file in the API
image and not the scanner's, and the panel said active while every scanned finding was scored by the heuristic. That
last case is the one the rule was meant to prevent.

**"Version" was the file format, not the model.** Each model showed a version, and the PR described it as one that
"tracks retrains." It was each package's `ArtifactVersion` constant:

```go
const ArtifactVersion = 2 // internal/prioritize
```

That number changes when the encoding changes: a new feature, a different layout. The loader rejects an artifact with
the wrong one, which is exactly what it's for. But retraining on new data with the same encoding produces a different
model with the same version. Two prioritizers trained a month apart, with different weights and different behavior,
both showed "v2." So the panel could tell you which format was loaded, not which model.

I fixed both (PR #303).

# Ask the processes that do the work

Every process now writes down what it built. At startup, and every minute after, the API, harvester and scanner each
upsert a row in a new `model_status_reports` table, keyed by hostname and process name. The row holds the same
statuses the constructors already produce, plus one thing they didn't record before: which models this process
actually *runs*. Every process builds the full roster, but only the scanner runs the nuclei selector, so the
harvester's opinion about the selector shouldn't count.

The endpoint merges the fresh reports, the ones from the last five minutes, with a few rules:

- **Only processes that run a model count for it.**
- **The overall status is the lowest one reported.** If the scanner loaded the trained prioritizer and the harvester
  fell back to the heuristic, the panel says baseline. It never claims more than the weakest node is doing.
- **Disagreement is shown, not averaged.** When the processes don't match, the model is flagged inconsistent and the
  panel lists each process with its status, so "loaded on one box, missing on the other" is right there.
- **Silence is its own status.** If processes are reporting but none that runs a model has reported, it's "Not
  reporting," not the API's guess. While the scanner is down, the selector's row says so.
- **No reports at all means the local view.** A single-process dev setup, or the first minute after a deploy, gets
  what the API built, same as before.

Freshness is measured on the database's clock, not each process's, so a node with a drifting clock can't make its
report look newer than it is.

The test that matters most is the scenario from above, run against a real database: the API's own registry says
active, a scanner reports baseline, and the endpoint answers baseline, attributed to the scanner.

# A hash, not a version

Each loaded artifact is now identified by the SHA-256 of its file, and the panel shows the first twelve characters
next to the format version. Two prioritizers trained a month apart now look different, because they are different.
The bundled embedding model reports the hash it's already pinned to at startup. The change-anomaly models, which are
one file per org since the previous post's fix, report a digest over the whole set plus a count of orgs with their
own model. And when the artifact records when it was trained (the anomaly format does), that date shows too.

When the processes disagree, the panel doesn't name an artifact at all. A hash that's true for one node and false for
another would be the same mistake again.

# Fin

I built this page specifically so it couldn't lie, and then found out it was being perfectly honest about the wrong
process. That stung a little, but it's also exactly why I like writing these posts: walking the code end to end for
an article finds things that reviewing a diff never does.

If there is anything to take away from this, it's to define "active" by what actually loaded, not by what's
configured, since a flag says what you asked for and only the load result says what you got. Let the code that builds
each model report its status, instead of a handler re-deriving it from config and slowly drifting. Treat "nothing"
and "no answer" as different things on screen. Report status from the processes that actually do the work, because
the one serving the dashboard is rarely the one running the thing on the dashboard. And remember that a format
version isn't a model version; if two different models can show the same number, that number doesn't identify
either of them.
