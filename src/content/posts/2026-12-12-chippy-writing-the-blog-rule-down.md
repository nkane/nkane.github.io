---
title: "Chippy: Writing the Blog Rule Down"
description: "Every chippy PR gets a long-form post on this blog, but chippy's own conventions file never said so; only nessy's did. A two-line change to CLAUDE.md, and why a convention that lives only in a sibling repo or in someone's memory isn't a convention."
pubDate: 2026-12-12
tags: ["engineering", "6502", "emulator", "process", "writing"]
---

# The smallest PR of the week

So, here I am writing a whole post about a two-line diff. Chippy PR [#560](https://github.com/nkane/chippy/pull/560) adds one paragraph to the repo's `CLAUDE.md`:

> **Blog.** Every piece of work also gets a long-form post on the blog (`nkane/nkane.github.io`, Astro): `src/content/posts/YYYY-MM-DD-slug.md` with `title` / `description` / `pubDate` / `tags` frontmatter. Future-dated posts don't render, and the slug drops dots (`v1.13` → `v113` in the built URL). Ship it as a separate PR in that repo, in the retrospective style of the existing chippy / nessy posts, and link the chippy PR from the post. Each release gets its own release post.

That's the rule this blog has been running on for months. Every chippy and nessy PR, from the 65816 core to a one-line lint fix, has a post here. The rule just wasn't written down where chippy's conventions live.

# Where conventions were living

Chippy's `CLAUDE.md` is the file that says how work gets done in the repo: one issue per branch, Conventional Commits, squash-merge, the quality bar (`go build`, `go test -race`, `golangci-lint`), and a long section called "Docs are part of every PR" listing what each PR must update: README, `docs/context.md`, the TUI help modal, ADRs.

nessy, the NES emulator carved out of chippy, has the same file, and its version has a **Blog** paragraph. Chippy's didn't. So the convention was only enforced in chippy because the same person (and the same assistant, carrying a memory note) worked on both repos and remembered.

That works right up until it doesn't. A convention that lives in a sibling repo, or in memory, fails the same way the completion bug from [the previous post](/posts/2026-12-12-chippy-four-commands-tab-never-heard-of/) did: two places are supposed to agree, and nothing checks.

You can't write a `go/ast` test for "did you write a blog post". What you can do is put the rule in the file people read before they start, next to the other "this ships with every PR" rules, so it shows up in the same checklist.

# What the paragraph pins down

Most of the paragraph is mechanical detail that has bitten me before:

- **Path and frontmatter.** Posts are Astro content files, `src/content/posts/YYYY-MM-DD-slug.md`. The content schema wants `title`, `description`, `pubDate` and `tags`. Leave one out and the build fails, which is fine, but it's a wasted round trip.
- **Future-dated posts don't render.** The site filters on `pubDate`. A post dated tomorrow merges cleanly, the deploy goes green, and the page simply isn't there. That one is confusing exactly once.
- **Slugs drop dots.** The v1.13 release post's file has `v1.13` in its name; the built URL has `v113`. I grepped the build output for `v1.13`, found nothing, and briefly thought the post hadn't built. Fun.
- **Separate PR, linked.** The post goes in the blog repo, not chippy, and links the chippy PR so you can go from the story to the diff.
- **Releases get their own post.** A release post covers the whole release, which is a different story from the individual PRs that went into it.

# Why a post per PR at all

The rule sounds like overhead, and for a PR like this one it nearly is. Here's why I keep it anyway.

**The post is the design review I don't otherwise get.** Chippy is a one-person project, so there's no reviewer asking "why not just make the switch a map?" Writing the post forces me to explain the alternatives I rejected, and more than once the explanation has fallen apart halfway through and sent me back to the code. The [WAI post](/posts/2026-12-11-chippy-wai-should-wait-not-halt/) exists in its current form because the first Step-wrapper design cost 8% on the benchmark and I had to say so in public.

**It's the changelog with the reasoning left in.** Commit messages and ADRs record what changed and the decision. Posts record the dead ends, the wrong first guess, the CI failure that turned out to be a 143-day-old green check. That's what I want to read in a year.

**Small PRs make short posts.** Nobody needs 2,000 words on a two-line change. This one is short, and that's fine; the rule is "every piece of work," not "every piece of work, at length."

# The change itself

Two lines in `CLAUDE.md`, one entry in `docs/context.md`, no code. The paragraph sits right after "A PR that adds a feature without updating its docs is incomplete," because a blog post is the same kind of obligation: it ships with the work, in the same pass, not as a cleanup later.

The PR is [chippy#560](https://github.com/nkane/chippy/pull/560), and it closes issue #558.

# Fin

If there is anything to take away from this, it's that a convention only exists if it's written down where the work starts. One that lives in a sibling repo or in somebody's memory is really just a habit, and habits drift the same way two hand-kept lists do. When you can't write a test for it, the next best thing is putting it in the same checklist as everything else that ships with a PR, and then actually following it, even when the post ends up being about two lines.
