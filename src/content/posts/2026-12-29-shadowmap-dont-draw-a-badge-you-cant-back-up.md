---
title: "ShadowMap: Don't Draw a Badge You Can't Back Up"
description: "Putting ML signals on the rows they touched: an anomaly chip, an AI-identified badge, a grouping chip and a Signals drawer that names the model behind each one. Why the Prioritized badge waited a release for its data to exist, and how the other three still can't tell a model from its fallback."
pubDate: 2026-12-29
tags: ["engineering", "machine-learning", "shadowmap", "frontend", "product"]
---


# Proof on the row

The Intelligence panel answers "which models are running?" It doesn't answer the question a user actually has while
triaging, which is "did a model have anything to do with *this*?" So the last part of the ML epic put the signals on
the rows they touched (#253), with a drawer that explains each one (#254).

There are three of them on day one:

- **Anomaly**, on the activity feed: `⚡ Anomaly 0.82`, from the change-anomaly scorer. It only shows at 0.5 or
  above, in the medium severity color up to 0.75 and the high one after that, and there's a "Most anomalous" sort that ranks the feed by it.
- **AI-identified**, on findings: the banner classifier relabeled a service that the rule-based fingerprinting wasn't
  sure about, with the classifier's confidence next to it.
- **Grouped**, on findings: semantic dedup put this finding in a cluster with near-duplicates.

Every badge renders only when its signal is present. A finding no model touched looks exactly like it did before.
No empty "Signals: none" box, no grey placeholder chips. A row with nothing to say says nothing.

# The drawer names the model

The inline badge is the summary. Click a finding and the detail drawer has a Signals section that gives the number,
which model produced it, and what that means. For a classified service it reads "Classified by Banner Classifier
(v1), confidence 0.87 of 1.00," followed by a note that the label was applied because rule-based fingerprinting was
uncertain.

The section opens with one line of framing that I care about more than the rest of the page: "numeric outputs from
ShadowMap's in-process models, not autonomous decisions." Security people have been sold "AI-powered" for a decade
and have learned to distrust it. What they'll accept is a number, its source and its limits.

The model name and version come from the live `/v1/intelligence` roster, the same one the Intelligence panel uses. If
the roster can't be fetched, the drawer falls back to the model's static name *with no version*. It doesn't make one
up.

# The badge that waited

There was supposed to be a fourth badge: **Prioritized**, for findings the prioritizer scored above its alert
threshold. It didn't ship with the other three, and I think leaving it out was the best call in the epic.

The prioritizer runs at scan time. It looks at each new finding, scores it, and decides whether it alerts or gets
stored quietly. Then the score is thrown away. Nothing about that decision was saved on the finding. So when the
dashboard drew a finding, there was no field that said "the prioritizer surfaced this."

There were easy ways around that. Recompute the score at read time, or show the badge for anything critical or high
because that's roughly what the prioritizer would pick. Both would have looked right most of the time. Both would have
been a heuristic wearing an ML badge. The PR that added the other three listed Prioritized as deferred, "marker not
built here rather than dress a heuristic as ML," and opened an issue to store the decision first (#265).

That came next (#268). The decision is now written at the moment it's made:

```go
if score >= p.PrioThreshold {
	kept = append(kept, id)
	alerts[id] = store.PriorityDecision{Score: score, Alerted: true}
}
```

Two nullable columns on `findings`, `prioritizer_score` and `prioritizer_alerted`, are set only for findings the
prioritizer actually alerted. Muted findings and unscored findings both stay NULL, so the set of findings with the
badge is exactly the set the prioritizer surfaced. The write is best-effort: if it fails, the finding just has no
badge, and which findings alert doesn't change. With the prioritizer turned off, nothing is written and the findings
list is byte-for-byte what it was.

Then the badge, which reads the stored decision and never recomputes it.

# What the badges still can't tell

Writing this post, I lined the badges up against what the previous post found about the status panel, and the same
problem shows up on every row. A badge says "model." It doesn't know whether a model produced its number.

Every one of these signals has a heuristic fallback. That's deliberate: a missing or stale artifact should never
break a scan. With the flag on and no artifact loaded, the scorer is:

| Signal | Fallback when no artifact loads |
|---|---|
| Anomaly | the rarity heuristic |
| AI-identified | the signature matcher in `bannerclass` |
| Prioritized | the prioritizer's heuristic |

That isn't an edge case. It's the default. Setting `SHADOWMAP_ANOMALY_ENABLED=true` with no model path gets you the
heuristic, and the activity feed's chip still has a tooltip that calls the number a "Change-anomaly model score" and
ends with "(ML signal, #249)."

Same for the other two. A finding the signature matcher relabeled gets "AI-identified." A finding the heuristic
prioritizer let through gets "Scored 0.71 of 1.00 by Finding Prioritizer (v2)." The database stores the score and
nothing about what produced it, so the dashboard has no way to word it differently. The Intelligence panel says
"baseline" in amber, and the finding three clicks away says "ML signal." That's the exact thing the Prioritized
deferral was meant to prevent, just one layer down: the data exists now, but it doesn't say where it came from.

Two smaller things come with it:

- **The version is today's, not the scoring-time one.** The drawer shows the roster's current version, so a finding
  scored months ago is credited to whatever is loaded now. And per the last post, that number is the artifact format,
  which a retrain doesn't change anyway.
- **One threshold, two scales.** The 0.5 cutoff for the anomaly chip comes from the autoencoder's calibration, where a
  typical change lands around 0.25 and 0.5 means one standard deviation out. The default rarity heuristic isn't on
  that scale. Routine churn scores close to zero, and any port the org has had exactly once before scores 0.5, so it
  gets a chip. The ordering is still sensible. The comment explaining the threshold just describes a different scorer.

The fix is to store where each signal came from, next to the signal. Each scored row would get the scorer's mode
(model or heuristic) and an artifact identity, and the copy would follow from it: "Anomaly 0.82 (rarity heuristic)"
in plain text, and the ML wording only when a model produced the number. It's the same rule the panel already
follows, applied per row.

# Takeaways

- **Render nothing when there's nothing.** A badge that only appears when its signal exists keeps the default view
  clean and makes the badge mean something.
- **Don't draw a badge before the data exists.** If the decision wasn't saved, the badge can only guess, and a guess
  with an ML label is worse than no badge.
- **Name the source in the explanation.** A number, the model that made it and what it means is something a skeptical
  user can check.
- **Save where a number came from, not just the number.** Any system with a fallback has two possible sources for
  every value, and only the write path knows which one it was.
- **Write the persisted decision once and read it many times.** Recomputing at read time gives you today's answer to
  yesterday's question.
