---
title: "Chippy: A Handoff Doc That Still Said \"Start With #449\""
description: "Chippy's context doc is the file you read first in a new session, and its top section was six months stale: a suggested first issue that shipped in June, release notes out of order, and an ADR count five behind. How it got there and what keeps it honest now."
pubDate: 2026-12-14
tags: ["engineering", "6502", "emulator", "process", "documentation"]
---

# The file you read first

This one's a docs post; however, it's one worth writing down. Chippy has a file
called `docs/context.md`. Its header calls it a "Project Context Dump": the running understanding of the project,
anything not visible from `git log` or the code. Section 0 is "Where we are right now (session handoff)", the paragraph
you read when you sit down after a break, or when a fresh AI session needs to know what's going on.

After the v1.13.0 release I read it top to bottom while filing follow-up tickets, and Section 0 was wrong in ways that
would send a newcomer straight to the wrong place:

- **"Suggested opener: #449."** Issue #449 was the first step of the TUI-via-DAP migration. It shipped in v1.7.0, in June. Six releases ago.
- **A "Theme A–E" plan for v1.7**, with sub-bullets for each theme. All of it shipped.
- **"2 open issues outside the v1.7 set (#480 done-pending-merge, #481 epic)."** Both closed months ago.
- **"ADRs current through v1.8.0 (0001–0011)."** They run through 0016.
- **Release bullets out of order:** v1.10, v1.11, v1.13, v1.12, v1.6, v1.9, v1.8, v1.7.

Below Section 0 things were mostly fine. The "Merged PRs of note" log was current, because every PR adds a line to it.
All of the rot was in the summary at the top, which is, of course, the one part everybody actually reads.

# How a summary rots while the log stays fresh

The repo's rule is that docs ship in the same PR as the change, and `docs/context.md` is on that list. PRs follow it:
each one appends its entry under "Merged PRs of note" and, at release time, the release gets a bullet in Section 0.

What no PR does is *remove* anything from Section 0. Adding is local: you know your change, so you write your line.
Removing means noticing that some other line, written by some other PR months ago, stopped being true. "Suggested
opener: #449" wasn't wrong when #449 merged; it became wrong the moment the next session didn't need it, and no PR ever
owned that moment.

The order problem is really the same thing. Each release bullet got inserted near wherever the previous edit happened to
be, so the list grew in the order of where the cursor was, not the order of releases.

# The refresh

PR [chippy#561](https://github.com/nkane/chippy/pull/561) (issue #556) is docs-only:

- Release bullets now run newest first, v1.13 down to v1.6.
- Removed the shipped v1.7 theme plan, the #449 opener, the DMC-DMA "in progress" block (its v1.8 release bullet already says what shipped), and the stale open-issue count.
- Added what Section 0 should say *now*: what's on `main` since v1.13.0 (#559, #560), the current lane (epic #529: peripherals and 65816 accuracy), the blog-post-per-PR rule from [the last post](/posts/2026-12-12-chippy-writing-the-blog-rule-down/), and ADRs through 0016.
- One stale note further down: the v1.10 bullet called remote 65816 bank reads over DAP (#510) "unreleased". It shipped in v1.11.0.
- The "Open issues" and "Next Steps" sections now list the live tracker, with #551 (the `jmp *` halt heuristic that freezes the clock for interrupt-driven idle loops) flagged as next.

The diff is 16 lines in, 33 out. I'd say a refresh that removes more than it adds is a decent sign the doc had been
growing only by appending.

# Keeping it honest

There's no test for "Section 0 is true," and I'm not going to write a linter for prose. Two cheaper habits instead:

1. **Section 0 states the present, not a plan.** "Suggested opener" lines are plans, and plans go stale on completion. The replacement points at §8 and the epic instead of naming an issue inline, so when the epic changes there's one place to update.
2. **Release time is refresh time.** Cutting a release already means editing Section 0 (the release bullet) and writing an ADR. Reading the rest of the section in that same pass, and deleting what's no longer true, is a few minutes.

# Fin

If there is anything to take away from this, it's that an append-only habit keeps a log fresh but slowly rots a summary,
because nobody owns the moment a line stops being true. The handoff doc's job is to be right on the first read, so keep
the top section about the present, and tie the cleanup to something that already happens, like a release. Right now it's accurate, and it should stay that way until the next release, when I re-read it.
