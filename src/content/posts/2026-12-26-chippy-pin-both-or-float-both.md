---
title: "Chippy: Pin Both or Float Both"
description: "Chippy's CI installed whatever Go was newest next to a linter pinned to one version, and the gap broke lint on PRs that changed nothing. The fix pins Go in go.mod, makes all 14 setup-go steps read it, adds a weekly scheduled run, and writes down the rule that the two get bumped together."
pubDate: 2026-12-26
tags: ["engineering", "6502", "emulator", "go", "ci", "process"]
---

# The follow-up I promised

Two weeks ago I wrote about [the Dependabot PR with 143-day-old green checks](/posts/2026-12-11-chippy-the-dependabot-pr-with-143-day-old-green-checks/).
Short version: chippy's CI installed Go with `go-version: 'stable'`, which means "whatever is newest today," while
golangci-lint was pinned to v2.12.2. Over the summer, "newest" moved from Go 1.26 to 1.27, Go 1.27 writes a newer
export-data format than that linter can read, and lint broke on every PR, including ones that only touched docs.

The fix in that post was a linter bump ([chippy#545](https://github.com/nkane/chippy/pull/545)). To be clear, that
only fixed the symptom. The cause was still in `ci.yml`, and the post ended with an issue number, [#547](https://github.com/nkane/chippy/issues/547),
and the line "pin both or float both." This is that PR.

# Why one pinned and one floating is the worst combination

There are three consistent ways to manage the two versions, and of course chippy was using the inconsistent fourth.

**Float both.** Install the newest Go and the newest linter every run. Breakages from a new Go mostly go away,
because the newest linter is usually built with the newest Go. But every linter release brings new checks, and they
fail PRs on code nobody touched. The [last post](/posts/2026-12-11-chippy-the-dependabot-pr-with-143-day-old-green-checks/)
showed exactly that: bumping to v2.15.0 turned up an `errcheck` finding in a file that hadn't changed in months. With
the linter floating, that would have shown up on some random PR, on whatever day the linter shipped.

**Pin both.** Go and the linter are fixed versions in the repo. Nothing changes until a PR changes it, and that PR
is where any breakage shows up, with the version bump right there in the diff.

**Pin the linter, float Go.** What chippy had. The linter can't read export data from a Go newer than the one it
was built with, so every Go release that changes that format breaks lint, on whatever PR happens to be open,
with an error (`export data version 5 is greater than maximum supported version 4`) that says nothing about Go
versions unless you already know.

I went with pin both. It turns every upgrade into something I do on purpose, and if an upgrade is going to break
something, that's exactly where I want to find out about it.

# Where the pin lives

Go has a standard place to put this: the `toolchain` directive in `go.mod`.

```
go 1.26.2

toolchain go1.27.5
```

The two lines mean different things, and the PR keeps them separate. `go 1.26.2` is the **language minimum**: the
oldest Go that can build chippy, which matters to anyone importing the `cpu` package as a library. It didn't change.
`toolchain go1.27.5` is the Go that **this repo's builds use**. Since Go 1.21, the `go` command reads it and will
download that toolchain if the local one is older.

Then every `setup-go` step reads its version from that file instead of floating:

```yaml
- name: Set up Go
  uses: actions/setup-go@v7
  with:
    go-version-file: go.mod
    cache: true
```

`setup-go` uses the `toolchain` line if there is one, and falls back to the `go` line otherwise. One version, one
place, and the CI config doesn't mention a Go version at all.

# Fourteen steps, not twelve

Most of the diff is the same two-line change repeated. `ci.yml` has twelve jobs that install Go: build and test,
lint, the Klaus Dormann interrupt test, the Wolfgang Lorenz subset, Tom Harte's per-cycle suites, the DAP end-to-end
session, the exhaustive decimal test, the perf gate, govulncheck, the WASM build, the VHS demo smoke test and the
ROM builder.

The part I didn't see coming was outside of `ci.yml` entirely. nessy made the same change two days earlier, in [nessy#112](https://github.com/nkane/nessy/pull/112), and
its Pages and release workflows were already fine. Chippy's weren't: `pages.yml` and `release.yml` also said
`go-version: 'stable'`. So chippy's **releases** were being built with whatever Go was newest on the day of the tag,
not the Go that CI had tested. A release built with a different compiler from the one that passed the tests is a
small risk; however, there's just no good reason to take it. All 14 steps now read `go.mod`, and a release builds with exactly the
toolchain CI verified.

# A green badge should mean something

The other half of the old post's lesson was that `main` showed a green badge from July to December while CI was
actually broken. Nothing had run, so nothing had failed. It's kind of funny when you think about it; the badge was technically telling
the truth the whole time, just about a run from months ago.

Pinning Go removes the specific drift that caused this break, but not every kind. Runner images get updated. Actions
get new major versions. Apt mirrors change (chippy has an open issue right now about the VHS smoke job failing when
`packages.microsoft.com` returns a 403 during `apt-get update`). In an idle repo, any of these can break CI for
months without anyone noticing.

So `ci.yml` gets a schedule:

```yaml
on:
  push:
    branches: [main]
  pull_request:
  # Weekly run on main so an idle repo can't hide toolchain drift (#547).
  schedule:
    - cron: '0 12 * * 1'
```

Every Monday at noon UTC, CI runs against `main` whether or not anything changed. That costs one CI run a week, and it
means drift shows up within a week, not months later on someone's unrelated PR. The first scheduled run has already come
in, and I'm happy to report it was green.

# Writing the rule down

The last piece is the one that makes the next upgrade go smoothly. Pinning both versions only works if they're bumped
together. Bump Go alone and you're back to a linter that can't read the export data; bump the linter alone and you get
new checks without having decided to take them.

So chippy's `CLAUDE.md` gets a short section:

> **Go toolchain in CI.** CI, Pages and release all install Go from `go.mod`. Never float to `go-version: 'stable'`:
> golangci-lint is pinned in `ci.yml` and can't read a newer Go's export data, so a floating Go breaks lint on
> unrelated PRs. Bump the `toolchain` line and the golangci-lint `version` **together, in one PR**.

That's the same reason as [writing the blog rule down](/posts/2026-12-12-chippy-writing-the-blog-rule-down/): a
convention that only lives in one person's memory, or in a sibling repo, isn't a convention. nessy had this rule;
chippy has it now too. The decision also went into ADR 0016 as D7, with the rejected option (floating the linter too)
and the reason it lost.

# Testing a CI change

A change like this can't really be tested locally. I ran `go build`, `go test` and `golangci-lint run` on Go 1.27.5,
which all passed with 0 lint issues, but that only shows the pinned toolchain works. The real test was the PR's own CI
run: every job's `setup-go` step had to report Go 1.27.5, not whatever was newest. They did.

# Fin

This was a pretty small PR, mostly the same two-line change repeated fourteen times, but it closed out something that
had been on my mind since the Dependabot post. The surprise for me was `release.yml`. I went looking for the problem
in CI and found the same drift in the workflow that builds what people actually download.

If there is anything to take away from this, it's that version pins come in pairs. If one tool reads another tool's
output, pin both or float both, because pinning just one gets you the downsides of each. Keep the language minimum and
the build toolchain separate in `go.mod`, since library users care about the first and CI cares about the second.
Check your release workflows too, not just CI. And a weekly scheduled run is a cheap way to turn a green badge back
into something that means "this works today."

The PR is [chippy#549](https://github.com/nkane/chippy/pull/549), and it closes issue #547.
