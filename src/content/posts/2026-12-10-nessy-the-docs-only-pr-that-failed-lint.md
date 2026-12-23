---
title: "Nessy: The Docs-Only PR That Failed Lint"
description: "A one-file Markdown change to nessy failed CI because the Go toolchain floated to 1.27 while golangci-lint stayed pinned to a release that couldn't read 1.27's export data. The fix was one line; the lesson is about which versions move together."
pubDate: 2026-12-10
tags: ["engineering", "nes", "emulator", "ci", "go", "tooling"]
---

# A red X on a Markdown change

There's something a little insulting about a red X on a PR that only touches Markdown. After the v1.0
code tracks merged, nessy went quiet for a few months, and the last CI run on `main` was in July. When I
came back to it in December, the first thing I did was a small, boring cleanup:
[nessy#108][pr-108], which brought the repo's `CLAUDE.md` back in line with what had actually shipped.

That file had drifted in exactly the ways project notes do after a release. One section still said the
`dmc_dma_during_read4` fix was "staged behind a temporary `go.mod` replace," months after chippy v1.8.0
shipped it and the `replace` was removed. Another said `go.mod` pins chippy `v1.5.0`, when it pins
`v1.12.0`. The v1.0 epic table had no status column, so nothing said that only two gates were left. To be
clear, none of this was wrong when it was written; it went stale because nobody reads the notes while
things work.

The PR changed one Markdown file and zero Go code. CI failed anyway, on `lint`:

```
internal/nes/ines.go:8:2: could not import errors (...
  could not load export data: internal error in importing "internal/goarch"
  (cannot decode "internal/goarch", export data version 5 is greater than
  maximum supported version 4); please report an issue)) (typecheck)
```

Tests, the accuracy ROM suite, the perfgate and the Linux and Windows builds were green, and the macOS
jobs were still queued. Only the linter complained, and it was complaining about `import "errors"`. Yes, the standard library
`errors` package.

## What actually broke

It turns out two lines in `ci.yml` disagreed about what year it was.

```yaml
- uses: actions/setup-go@v6
  with:
    go-version: 'stable'        # floats: whatever Go is newest today

- uses: golangci/golangci-lint-action@v9
  with:
    version: v2.12.2            # pinned: frozen at one release
```

`go-version: 'stable'` means "the newest Go release," so it moves on its own. In July that was Go 1.26.
By December it was **Go 1.27.5**. The linter, on the other hand, was sitting pinned to golangci-lint v2.12.2.

golangci-lint type-checks your code by loading compiled package data from the Go installation it runs
against, including the standard library. The format of that data has a version number, and Go 1.27
writes **version 5**. golangci-lint v2.12.2 was built with an older Go whose reader stops at version 4.
So the linter couldn't load `internal/goarch`, which every standard library package depends on, and
every import failed.

Nothing in the repo changed between July and December; the floating version moved and the pinned one
didn't. Any PR, including one that only touched a comment, would have failed the same way. `main` itself
was only green because no CI had run on it since July, which is a fun thing to realize.

## The fix

[nessy#110][pr-110] bumps the pin from v2.12.2 to v2.16.0, a release that can read Go 1.27's export data. Before opening
the PR, I installed v2.16.0 locally against Go 1.27.5 and ran `golangci-lint run ./...`: `0 issues`. Then
#110 went green in CI, merged, and #108 was rebased onto it and went green too.

It's a one-line diff:

```diff
-          version: v2.12.2
+          version: v2.16.0
```

## The real problem is still there

The bump fixes today; however, it doesn't fix the cause. Whenever a future Go release changes the export data
format again, `'stable'` will move to it on its own, and the pinned linter will break again, on a PR that has
nothing to do with it.

The rule I took from this is that **a pinned tool and a floating toolchain will drift apart, so choose to pin
both or float both.**

- **Pin both.** Point `setup-go` at `go.mod` (`go-version-file: go.mod`) and treat Go upgrades as
  deliberate PRs that bump the linter in the same change. nessy's release workflow already does this.
  CI is the odd one out.
- **Float both.** Let the linter float with Go as well. That breaks less often, but when the linter
  adds new checks, PRs start failing on code that hasn't changed.

For a project that goes quiet for months at a time, pinning both is the better option, because its
failures happen when someone deliberately upgrades Go, which is exactly when you expect them. Floating
fails at random on a stranger's PR.

That's what [nessy#112][pr-112] does. `go.mod` gains a `toolchain go1.27.5` line, while the `go 1.26.2`
language minimum stays the same. `setup-go` v6 prefers the `toolchain` directive when one is present, so every
CI job now installs exactly that Go. All eight `setup-go` steps in `ci.yml` switch to
`go-version-file: go.mod`, the same as the release workflow. The repo's `CLAUDE.md` now has a rule that the
`toolchain` line and the golangci-lint version are bumped together, in one PR.

## Fin

What stuck with me is that the CI breakage and the `CLAUDE.md` drift had nothing to do with each other,
yet both had the exact same cause: months without changes. Nothing was edited, and still two things
quietly went wrong.

If there is anything to take away from this, it's that a quiet repo keeps changing even when you don't
touch it. Docs rot while you aren't looking, because notes describe the repo at the moment they're
written, so making a docs pass the first PR after any quiet stretch is cheap and catches it. A green
`main` also only means nothing has run lately; `main` showed green from July to December, but that was
the result of the last run, not the state of the repo. When a repo has been idle, rerun CI on `main`
before trusting that badge. A scheduled weekly run would have caught this months before a PR did, so
#112 adds one: `ci.yml` now also runs every Monday on a `schedule` trigger.

[nessy-repo]: https://github.com/nkane/nessy
[pr-108]: https://github.com/nkane/nessy/pull/108
[pr-110]: https://github.com/nkane/nessy/pull/110
[pr-112]: https://github.com/nkane/nessy/pull/112
