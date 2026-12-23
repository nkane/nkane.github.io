---
title: "ShadowMap: Don't Draw a Badge You Can't Back Up"
description: "Putting ML signals on the rows they touched: an anomaly chip, an AI-identified badge, a grouping chip and a Signals drawer that names the model behind each one. Why the Prioritized badge waited a release for its data to exist, and how the badges learned to tell a model from its fallback."
pubDate: 2026-12-29
tags: ["engineering", "machine-learning", "shadowmap", "frontend", "product"]
---


# Proof on the row

Security folks have been hearing "AI-powered" for a long time now, and a lot of them have learned to tune it out. So
when it came time to put ShadowMap's ML signals in front of users, I wanted every badge to be something I could
defend if someone skeptical asked me "how do you know?"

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
There's no empty "Signals: none" box and no grey placeholder chips. If a row has nothing to say, it just doesn't say
anything.

# The drawer names the model

The inline badge is the summary. Click a finding and the detail drawer has a Signals section that gives the number,
which model produced it, and what that means. For a classified service it read "Classified by Banner Classifier
(v1), confidence 0.87 of 1.00," followed by a note that the label was applied because rule-based fingerprinting was
uncertain.

The section opens with one line of framing that I care about more than the rest of the page: "numeric outputs from
ShadowMap's in-process models, not autonomous decisions." Security people have been sold "AI-powered" for a decade
and have learned to distrust it. What they'll accept is a number, its source and its limits.

When it shipped, the model name and version came from the live `/v1/intelligence` roster, the same one the
Intelligence panel uses. If the roster couldn't be fetched, the drawer fell back to the model's static name *with no
version*. It didn't make one up. That turned out to be only half of the honesty it needed, which is the rest of this
post.

# The badge that waited

There was supposed to be a fourth badge: **Prioritized**, for findings the prioritizer scored above its alert
threshold. It didn't ship with the other three, and looking back, I think leaving it out was the best call I made in
the whole epic.

The prioritizer runs at scan time. It looks at each new finding, scores it, and decides whether it alerts or gets
stored quietly. Then the score is thrown away. Nothing about that decision was saved on the finding. So when the
dashboard drew a finding, there was no field that said "the prioritizer surfaced this."

There were easy ways around that. Recompute the score at read time, or show the badge for anything critical or high
because that's roughly what the prioritizer would pick. Both would have looked right most of the time, and both would have
been a heuristic wearing an ML badge as a costume. The PR that added the other three listed Prioritized as deferred, "marker not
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

# What the badges couldn't tell

Writing this post, I lined the badges up against what the previous post found about the status panel, and the same
problem showed up on every row. A badge said "model." It didn't know whether a model produced its number.

Every one of these signals has a heuristic fallback. That's deliberate: a missing or stale artifact should never
break a scan. With the flag on and no artifact loaded, the scorer is:

| Signal | Fallback when no artifact loads |
|---|---|
| Anomaly | the rarity heuristic |
| AI-identified | the signature matcher in `bannerclass` |
| Prioritized | the prioritizer's heuristic |

That isn't an edge case. It's the default. Setting `SHADOWMAP_ANOMALY_ENABLED=true` with no model gets you the
heuristic, and the activity feed's chip still had a tooltip that called the number a "Change-anomaly model score" and
ended with "(ML signal, #249)."

Same for the other two. A finding the signature matcher relabeled got "AI-identified." A finding the heuristic
prioritizer let through got "Scored 0.71 of 1.00 by Finding Prioritizer (v2)." The database stored the score and
nothing about what produced it, so the dashboard had no way to word it differently. The Intelligence panel said
"baseline" in amber, and the finding three clicks away said "ML signal." That's the exact thing the Prioritized
deferral was meant to prevent, just one layer down: the data existed, but it didn't say where it came from.

Two smaller things came with it:

- **The version was today's, not the scoring-time one.** The drawer showed the roster's current version, so a finding
  scored months ago was credited to whatever was loaded now. And per the last post, that number was the artifact
  format, which a retrain doesn't change anyway.
- **One threshold, two scales.** The comment on the anomaly chip's 0.5 cutoff explained it with the autoencoder's
  calibration, where a typical change lands around 0.25 and 0.5 means one standard deviation out. The default rarity
  heuristic isn't on that scale: routine churn scores close to zero, and any port the org has had exactly once before
  scores 0.5.

# Save the source with the score

The fix is the rule from the takeaways below, applied to every signal (PR #304). Each stored score now records what
produced it, written at the same moment as the score:

| Signal | Where the source lives |
|---|---|
| Anomaly | `change_events.anomaly_source` |
| Prioritized | `findings.prioritizer_source` |
| AI-identified | `classifier_source` in the finding's detail, next to its confidence |

The value is one of two strings: `model:` followed by the first twelve characters of the artifact's SHA-256, or
`heuristic`. The hash is the one the Intelligence panel now shows, so a badge and the panel point at the same file.
The anomaly source is per org, since each org now has its own model or none.

The dashboard words everything from that string:

- **A model produced it:** the ML wording stays. "AI-identified," "ML signal," and the drawer says "Finding
  Prioritizer model (artifact 0123456789ab)."
- **The fallback produced it:** the classifier badge just says "Identified," the anomaly chip carries a small
  "heuristic" tag, and the tooltip says "heuristic, not a trained model."
- **Nobody knows:** rows scored before this change have no source, and there's no honest way to backfill one. They
  get neutral wording: no ML claim and no version.

The drawer's attribution now comes from the stored source, not the roster. The roster only supplies the display name.
A finding scored by last month's model keeps last month's artifact, even after a retrain.

The anomaly threshold stayed at 0.5. Its comment now explains what 0.5 means on both scales: one standard deviation
out for the trained model, and "a port, technology or change kind this org has barely seen" for the heuristic. On both,
at or above 0.5 is worth a look.

Semantic dedup is the one signal with no fallback. When it's on, the bundled model did the grouping, so its chip
keeps saying so.

# Fin

The part of this I'm proudest of is still the badge that waited. It would have been really easy to ship four badges
instead of three and nobody would have noticed for a long time. Of course, the punchline is that the other three had
a quieter version of the same problem, and it took writing this post for me to see it.

If there is anything to take away from this, it's to render nothing when there's nothing, so a badge only shows up
when its signal exists and actually means something when it does. Don't draw a badge before the data behind it
exists, because a guess with an ML label is worse than no badge at all. Name the source in the explanation; a number,
what produced it and what it means is something a skeptical user can check. Save where a number came from, not just
the number, since any system with a fallback has two possible sources for every value and only the write path knows
which one it was. And write a decision once and read it many times, because recomputing at read time gives you
today's answer to yesterday's question.
