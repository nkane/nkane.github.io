---
title: "Chippy: The Dependabot PR With 143-Day-Old Green Checks"
description: "I merged a Dependabot bump to chippy's GitHub Actions because every check was green. The checks had run in July. In December, main went red on lint, and the bump wasn't even the cause: the Go toolchain had floated to 1.27 underneath a pinned linter."
pubDate: 2026-12-11
tags: ["engineering", "6502", "emulator", "ci", "go", "tooling"]
---

# Green checks, red main

This one is a little embarrassing, but it's a good one to write down. Coming back to chippy in December, the first thing I did was clear the open PRs before starting new work.
There was exactly one: [chippy#540][pr-540], a Dependabot bump of the gh-actions group, mostly
`actions/setup-go` from v6 to v7 across every job in `ci.yml`. All checks were green. It was a dependency bump
from a bot, the kind of PR that's easy to merge without much thought, so needless to say I squash-merged it.

The CI run on `main` that the merge triggered failed on `lint`:

```
symbols/symbols.go:16:2: could not import os (...
  could not load export data: internal error in importing "internal/cpu"
  (cannot decode "internal/cpu", export data version 5 is greater than
  maximum supported version 4); please report an issue))) (typecheck)
```

Great. A few minutes later, the PR I'd just opened for the 6522 VIA ([chippy#543][pr-543]) failed the same way, on code
it had never touched.

## The checks were from July

The detail I'd skipped was **when** those green checks ran. #540 was opened on 2026-07-20, and its checks
completed a minute later. I merged it on 2026-12-10, 143 days later, and nothing had re-run them since.

A PR's checks tell you the PR passed CI *at the moment they ran*, against whatever the outside world looked
like that day. For most PRs that's minutes before the merge, so the distinction doesn't matter; however, for a bot PR
that sits in the queue through a quiet stretch, it matters a lot, because CI doesn't only depend on the code in
the repo.

## The bump wasn't the cause

My first read was "the setup-go v7 bump broke lint." That turned out to be wrong, or at least only
incidentally right. The
setup-go steps in `ci.yml` all look like this:

```yaml
- uses: actions/setup-go@v7
  with:
    go-version: 'stable'
```

`'stable'` means "whatever Go release is newest today." In July that was Go 1.26. By December it was
**Go 1.27.5**. The lint job, meanwhile, pinned its tool:

```yaml
- uses: golangci/golangci-lint-action@v9
  with:
    version: v2.12.2
```

golangci-lint type-checks your code by loading compiled package data from the Go installation it's running
against, standard library included. That data has a format version. Go 1.27 writes version 5; golangci-lint
v2.12.2 was built with an older Go that can only read up to version 4. So it couldn't load `internal/cpu`,
which nearly every standard-library package depends on, and every import in the repo failed.

The last CI run on `main` before this was on 2026-07-10, with Go 1.26, and it was green. Any push to `main` in
December would have failed, whatever it contained, and #540 just happened to be the first one. The v7 bump was
the trigger, not the cause.

If that error looks familiar, it's because the exact same thing happened to nessy the same day, on a
[docs-only PR][nessy-lint-post]. Same toolchain float, same pinned linter, same "export data version 5", in two
repos sharing the same CI template and both idle since summer. Talk about consistency.

## The fix, and the new check that came with it

[chippy#545][pr-545] bumps the pin to golangci-lint **v2.15.0**, which is built with Go 1.27. I ran it locally
first, and of course it found one new problem in code that hadn't changed in months:

```
cmd/chippy/nessy_launcher.go:208:7: Error return value is not checked (errcheck)
	case <-done:
	     ^
```

That's the shutdown path for the nessy launcher. It sends the child process SIGINT, then waits on a channel
fed by `cmd.Wait()`. After a SIGINT, `Wait` returns a "signal: interrupt" error, which is expected, so the code
threw it away by receiving from the channel without binding the value. The newer errcheck flags that receive.
The fix keeps the behavior and makes the decision visible:

```go
case err := <-done:
	_ = err // the SIGINT-induced exit status is expected, not a failure
	return nil
```

This is the downside of upgrading a linter: the new version doesn't only read the new export format, it also
brings new checks. So the PR that fixes "lint can't run" also gets to fix whatever lint now finds.

#545 went green, merged, and then I brought #543 up to date with `main` (a merge from GitHub, not a
force-push) and it went green too.

## Fin

The annoying part here is that every individual step looked reasonable: a bot PR, all green, merged. The
problem was hiding in the one thing I didn't look at, which was the timestamp on those checks.

If there is anything to take away from this, it's to re-run old checks before merging. A green check on a PR
that's been open for months is a historical record, not a current one, so for bot PRs especially I'll update
the branch or re-run CI first; that costs one CI cycle, and it would have caught this on the PR instead of on
`main`. A green `main` badge also only means nothing has run lately. `main` showed green from July to
December, but that was the result of the last run, not the state of the repo, and since whenever Go 1.27
shipped CI had been broken with nothing running to show it. Finally, pin both or float both. The real problem
is still in `ci.yml`: a floating toolchain next to a pinned linter, so the next Go release that changes the
export format will break lint the same way, on whatever PR happens to be open. nessy fixed this in its
follow-up with a `toolchain` line in `go.mod`, every `setup-go` step reading from `go-version-file: go.mod`,
and a weekly scheduled CI run so an idle `main` gets re-checked. Chippy needs the same change. It's filed as
[chippy#547][issue-547], so the next Go upgrade happens in a PR that also bumps the linter, instead of breaking
a PR that has nothing to do with it.

[chippy-repo]: https://github.com/nkane/chippy
[pr-540]: https://github.com/nkane/chippy/pull/540
[pr-543]: https://github.com/nkane/chippy/pull/543
[pr-545]: https://github.com/nkane/chippy/pull/545
[issue-547]: https://github.com/nkane/chippy/issues/547
[nessy-lint-post]: /posts/2026-12-10-nessy-the-docs-only-pr-that-failed-lint/
