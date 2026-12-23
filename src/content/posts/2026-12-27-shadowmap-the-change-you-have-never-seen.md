---
title: "ShadowMap: The Change You've Never Seen Before"
description: "Continuous monitoring produces a lot of changes, and most of them are routine. Scoring each one against the org's own history with a rarity heuristic and a small autoencoder, keeping training and serving on one encoding, and the two places where the model wasn't per-org until I fixed them."
pubDate: 2026-12-27
tags: ["engineering", "go", "machine-learning", "shadowmap", "attack-surface"]
---


# Most changes are boring

A change feed for a big org is a lot to look at. Hundreds of rows, all shaped the same, and somewhere in there is
maybe one thing a human should actually care about.

Once ShadowMap is monitoring an org continuously, every scan gets diffed against the last one, and the diff engine
emits a change for anything that appeared, disappeared or changed. That's the feature people pay for. It's also a
firehose. A big org with autoscaling and a CDN generates a steady churn of subdomains coming and going and
certificates rotating, and all of that churn looks the same in a feed: one row per change, sorted by time.

The change that actually matters looks the same as all the others. Port 6379 opening on a host that has only ever
served 443 is one row. So is the fortieth nginx host the load balancer brought up this week. Severity helps a little,
but severity comes from what the asset is, not from whether it's normal *for this org*. A new Redis is alarming on a
marketing site and routine on a company whose product is a hosted cache.

So the question I wanted answered for each change (#249) is: how unusual is this, compared to what this org usually
does?

# Features relative to history

The core decision is that every interesting feature is relative to the org's own history. Nothing is measured against
some global idea of what's normal.

```go
type Features struct {
	ChangeKind string // asset_appeared | asset_disappeared | attribute_changed
	AssetKind  string // subdomain | service | other
	Severity   string // diff-assigned severity of the change

	// History-relative signals in [0,1], 1 = maximally unusual for this org.
	PortRarity  float64 // 1 = this port has never been seen for the org
	TechNovelty float64 // 1 = this tech/webserver has never been seen
	KindRarity  float64 // 1 = this change kind is rare in the org's history
	BurstRatio  float64 // this batch's change volume ÷ the org's typical batch
	HourNorm    float64 // time-of-change hour ÷ 24 (weak diurnal signal)
}
```

The rarities are deliberately simple. Port rarity is `1 / (1 + times this port appears in the org's inventory)`, so a
port the org has never had is 1.0, a port it has once is 0.5, and a port on forty hosts is close to zero. Tech novelty
is the same thing for the webserver or service name. Kind rarity compares how often the org produces this change kind
with what an even split across the kinds it has seen would give. Burst ratio is how many changes this scan produced
compared to the org's average batch, because twenty changes from an org that usually has four is a signal even when
each change looks routine.

All of that goes through one function, `Featurize(profile, record)`, and both the live pipeline and the offline
trainer call it. That's the boring part of ML that I've learned to do first: if training and serving compute features
in two places, they will drift, and the model will be quietly scoring inputs it never saw.

# The heuristic is the default

There are two scorers behind one interface. The default is a heuristic that just takes the strongest novelty signal:

```go
func (Baseline) Score(f Features) float64 {
	s := f.PortRarity
	s = math.Max(s, f.TechNovelty)
	s = math.Max(s, f.KindRarity)
	if f.BurstRatio > 2 {
		s = math.Max(s, clamp01(0.5+0.1*(f.BurstRatio-2)))
	}
	s += 0.05 * severityFraction(f.Severity)
	return clamp01(s)
}
```

Severity gets a five percent nudge at most. That's on purpose: if severity could push a score up on its own, every
critical finding would look anomalous and the score would just be severity again.

I ran it against a made-up org with 443 and 80 on forty hosts each, nginx everywhere, and a few hundred changes of
history. A new nginx host on 443 scores 0.04. An attribute change on an existing host scores 0.02. A Redis on 6379
scores 1.0. A scan that produces twenty changes against an average of four scores 0.8 even when every change in it is
routine. That's the ordering I wanted, and anyone can see why each number came out the way it did.

# The model, and why it's small

The second scorer is an autoencoder, trained per org on that org's change history. It squeezes the feature vector
(16 numbers when it shipped, 17 now; more on that below) through a 6-number bottleneck and tries to rebuild it.
Changes that look like the org's history rebuild well, and changes that don't, rebuild badly. The reconstruction error is the anomaly signal.

Training uses gomlx on its pure-Go `simplego` backend, so the gradients come from a real autodiff graph without cgo or
XLA. Serving doesn't use gomlx at all. Two small matrix multiplies are written out in plain Go:

```go
for j := 0; j < bottleneck; j++ {
	z := float64(m.B1[j])
	for i, xi := range x {
		z += float64(m.W1[i][j]) * float64(xi)
	}
	h[j] = z
}
```

A raw reconstruction error doesn't mean anything on its own, so training also records the mean and standard deviation
of the error over the training set. At serving time the error is z-scored against those and put through a logistic
centered one standard deviation above the mean: a typical change lands around 0.25, one standard deviation out is 0.5,
and a clear outlier heads toward 1.

The artifact loader checks the version and every dimension of every matrix, including the width of each row. That's
the lesson from the banner classifier, whose loader checked the row count and not the row widths, so a bad file only
failed later, at inference.

The heuristic stays the default because I can't yet show the model beats it. There's no labeled set of "changes a
human found interesting," so there's no held-out number to compare. The test that exists checks the model separates an
unusual change from routine churn after training. That's a sanity check, not an evaluation. Until there's a real
evaluation, I'd rather the model be something you can turn on than something that's on by default.

# Failing open, and the first-appearance trap

The whole feature is behind `SHADOWMAP_ANOMALY_ENABLED`, off by default. With it off, the pipeline doesn't build a
scorer, and change processing is byte-for-byte what it was before. With it on, a failure to load the org's profile
logs a warning and leaves the changes unscored. A score only ever adds information. It never hides a change.

One bug got caught before merge, and it's honestly one of my favorites. The first version built the port and tech counts from the
`assets` table. But by the time changes are scored, the pipeline has already saved the scan's observations, so the
brand-new port is already in `assets`. It was counting itself. Port rarity for a never-before-seen port came out as
`1 / (1 + 1) = 0.5` instead of 1.0, which halved the exact signal the feature exists to surface. The fix measures
novelty against the snapshot of known assets taken *before* the scan was saved.

# Where it wasn't per-org

Writing this post, I followed the trained model from the CLI to the pipeline, and it was less per-org than the code
comments said.

**One trained model scored every org.** Training was per org: `cli anomaly:train <org_id> <out>` read that org's
history and wrote an artifact. Serving loaded one artifact from `SHADOWMAP_ANOMALY_MODEL` when the process started and
handed it to the pipeline, and the pipeline scored every org's changes with it. The CLI's last line of output said
"the loaded artifact serves this org." It served every org on that node. Org B's changes were judged against what's
normal for org A, which is the opposite of the feature's whole premise. No tenant data crossed over (the model is
sixteen numbers in and sixteen out), but the scores were wrong for everyone except the org it was trained on. The
heuristic didn't have this problem, because it reads each org's profile at scoring time.

**Training and serving didn't use the same profile.** The trainer featurized historical changes against the org's
profile as it was *today*, built from the current `assets` table. That's the same first-appearance trap the serving
path was fixed for, just pointed at the past. A port that first appeared six months ago, and is still around, is in
today's inventory. So the training row for its appearance got a port rarity of 0.5 or lower, not the 1.0 it scored at
the time. The model learned that appearances usually come with low rarity. At serving time a real new port showed up
with rarity 1.0, which was further from "normal" than it should have been. `Featurize` is shared, so the *function*
couldn't drift, but the *inputs* to it already had.

A smaller one: the hour feature was the hour divided by 24, so 23:00 and 00:00 sat at opposite ends of the scale.

None of this mattered while the heuristic was the default, which is part of why it was. But the model could be turned
on with one environment variable, and that variable didn't know it was being shared. So I fixed all three (PR #301).

# A model per org, and history as it was

**Each artifact says whose it is.** The artifact format now records the org it was trained for, and both saving and
loading refuse a model without one. Serving reads a directory instead of a file, `SHADOWMAP_ANOMALY_MODEL_DIR`, and
keys each model by the org written *inside* the artifact, not the file name. The pipeline asks for a scorer per org:

```go
type Source interface {
	For(orgID uuid.UUID) Scorer
	// SourceFor names the scorer For returns, for the stored score.
	SourceFor(orgID uuid.UUID) string
}
```

An org with its own model gets it. Every other org gets the rarity heuristic. There's no path that hands one org's
model to another. A file that fails to load only drops its own org back to the heuristic, and two artifacts claiming
the same org is an error, because there's no safe way to pick one. The old single-file variable is still read, but
only so the process can log an error saying it's ignored and what replaced it. Quietly honoring it would have kept the
bug for anyone who had it set.

**The trainer replays history.** A new function, `TrainingFeatures`, rebuilds the profile each historical change was
scored against. Port and tech counts start from the current known assets, the same source the serving path counts,
and then walk history backwards, undoing each change before featurizing it:

```go
switch h.ChangeKind {
case models.ChangeAppeared:
	if firstEvent[i] {
		uncount(h.After, ports, techs)
	}
case models.ChangeAttribute:
	uncount(h.After, ports, techs)
	CountPortTech(h.Before, ports, techs)
}
```

Two details in there took a second look. Assets are never deleted in ShadowMap; a disappeared asset stays in the table
with a miss streak. So undoing a disappearance changes nothing, and an `asset_appeared` only created the asset if it's
the first event for that asset. A later one is a re-appearance of something that was in the inventory the whole time.

Kind counts and the average batch size go the other way: forwards, one scan's batch at a time, so a batch never sees
its own changes. That matches the serving path, which scores a batch before writing it.

The test that pins it down is the one from the paragraph above. A port's first appearance now trains at rarity 1.0,
and the same test shows the old path, featurizing against today's inventory, gives 0.5.

**The hour is on a circle.** It's now a sine and cosine pair, so 23:00 is as close to midnight as 01:00 is. That made
the vector 17 numbers, so the artifact format version went to 2, and v1 artifacts are rejected instead of being scored
against the wrong layout. Anyone with a trained v1 model drops back to the heuristic until they retrain, which is the
right failure for a model that was scoring every other org wrong anyway.

The same review turned up the same problem one package over: the finding prioritizer is also trained on one org and
served to all, and its trainer never sets the anomaly-score input that serving uses. That one is filed (#302).

# Fin

This feature taught me more about the boring parts of ML than the exciting ones. The model itself is a couple of
small matrix multiplies. The hard parts were making sure training and serving saw the same kind of input, that a new
port didn't count itself, and that "per-org" was true where the model got loaded, not just in the comments.

If there is anything to take away from this, it's to measure "unusual" against each tenant's own history, because
severity tells you how bad something would be and rarity tells you whether it's new here, and those are different
questions. Compute features in one function and call it from both training and serving, then double check that
both sides hand it the same kind of input. Watch out for a change counting itself if you save before you score.
Ship the heuristic first and make the model earn its place. And train on history as it actually was; if serving
scores against a snapshot from before the change, the trainer has to rebuild that snapshot instead of using today's.
