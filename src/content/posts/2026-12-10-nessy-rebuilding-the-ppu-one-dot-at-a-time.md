---
title: "Nessy: Rebuilding the PPU One Dot at a Time (the Missing Chapter of the Road to v1.0)"
description: "The PPU work between the v0.8 retrospective and the knownFail close-out: a phased per-dot 2C02 rewrite, the A12 low-time filter, two wrong theories about mmc3_test 4 and 6, a sprite-overflow bug that looked like a hang, and the narrow interfaces that let MMC5 talk to the PPU."
pubDate: 2026-12-10
tags: ["engineering", "nes", "emulator", "ppu", "mappers", "mmc3", "mmc5", "accuracy", "go"]
---

# The chapter I skipped

I've owed this one for a while. The road-to-v1.0 posts went straight from the
[v0.1–v0.8 retrospective][v08-post] to [clearing the knownFail list][accuracy-post] and then
[shipping][shipping-post]. Somewhere in the middle, the knownFail post mentions in a single line that
`mmc3_test` 4/6 closed, and the retrospective ends by saying a `feat/per-dot` epic is "heading toward
v0.9." That epic is the whole reason the accuracy post was able to happen at all, and I never wrote it up.

So, here I am filling that gap. It covers roughly a week of work in June (nessy #67–#88):

- Rewriting the 2C02 as a **per-dot fetch pipeline** in four phases, then deleting the batched
   renderer.
- The **A12 low-time filter** that per-dot fetching made necessary.
- **`mmc3_test` 4 and 6**: two wrong theories, then two small fixes.
- A **sprite-overflow** bug that looked like an init hang.
- The **optional interfaces** that let MMC5 talk to the PPU without making every cartridge do it.

## Why the batched renderer had to go

At v0.8 the 2C02 was a hybrid. The PPU ran its timing (vblank, NMI, the odd-frame skip) dot by dot,
but it **drew** a scanline at a time, and then faked the per-dot side effects games can observe:
sprite-0 hit, the MMC3 A12 line, and mid-frame scroll writes.

Mid-frame scroll worked through a **scroll-event log**. Every `$2005`/`$2006` write during rendering
was recorded with its dot, and the batched renderer replayed the log while drawing each line. That
handled most games; however, it was a second model of the PPU living next to the real one, and the accuracy gaps that were left (`mmc3_test` 4/6, sprite
overflow, anything sensitive to the exact dot of a fetch) all lived in the space between the two
models. A renderer that draws a line at once can't say on which dot it read a pattern byte, because it
never read one on any particular dot.

The fix was to stop approximating and just run the actual fetch pipeline, one dot at a time, in
`perdot.go`:

- the 8-dot background tile fetch (nametable, attribute, pattern low, pattern high) into 16-bit shift
  registers, drawing one pixel and shifting on each visible dot;
- the 321–336 prefetch of the next line's first two tiles, with the reload at 328 and 336;
- the `v` increment schedule across dots 1–256 and the prefetch window;
- sprite evaluation and fetch in the 257–320 window;
- sprite-0 hit latched on the exact dot it happens;
- the hardware's buggy sprite-overflow flag.

The intra-cycle order follows Mesen's `ProcessScanlineImpl` / `LoadTileInfo` / `GetPixelColor`.

## Four phases, each with an exact acceptance test

Replacing the core of a renderer is how emulators pick up subtle bugs for months, and I really didn't
want to spend the summer chasing them. So the rewrite went in behind a `perDotBG` flag that defaulted to **off**, and every phase had to match the old path
exactly before moving on.

**Phase 1 (#80): background only.** `bgTick` runs the tile fetch and shift registers.
`TestPerDotBG_MatchesBatched` renders a static screen through both paths and asserts the framebuffers
are **byte-for-byte identical**. With the flag off, no existing test, demo or accuracy ROM could see
any change.

**Phase 2 (#81): sprites and dot-exact sprite-0.** The same test grew sprites. It now also checks that
the sprite-0 hit flag agrees between the two paths. There was one intentional difference: the per-dot
path enforces the real **8-sprites-per-scanline limit**, while the batched path drew every sprite in
range. Per-dot is the correct behavior, so scanlines with more than 8 sprites were expected to differ,
and the demo goldens were scheduled to be regenerated.

**Phase 3 (#82): A12 from real fetches.** The MMC3 IRQ counter now sees the address bus the per-dot
pipeline actually drives. This one needed its own fix; see the next section.

**Phase 4 (#83): delete the old path.** Gone: `render.go` (`renderFrame`, `renderScanline`), the
batched sprite compositor, the per-scanline sprite-0 check, the whole scroll-event log and its
helpers, the `perDotBG` flag itself, and a dummy A12 read at dot 260 that existed
only to make the batched path clock MMC3. Net **−723 lines**.

The best part of phase 4, and honestly my favorite, is that scroll stopped needing
special handling. It falls out of `v` and `x`
on every dot, because that's how the hardware does it. The features that had only lived in the batched
path were moved into the fetch pipeline rather than kept alive beside it: the sprite-overflow
evaluation, painting the backdrop color when rendering is disabled, and MMC5's extended attributes and
CHR-bank context. Save states moved to **format v2**, since the PPU no longer had scroll fields to save.

Requiring byte-identical output against the old path is why this didn't turn into a long debugging
session, since every divergence that showed up was one I had chosen.

## The A12 filter per-dot fetching made necessary

MMC3's scanline IRQ counter is clocked by rising edges on PPU address line A12. Games keep background
patterns at `$0xxx` and sprite patterns at `$1xxx`, so A12 rises once per scanline when the sprite
fetches begin. If the edges are wrong, every status-bar split and raster effect in the MMC3 library
moves.

The batched renderer produced one tidy edge per scanline because, well, it emitted one. Real per-dot
fetches are much noisier. A12 goes high on **every** `$1xxx` pattern fetch and back low for the nametable and
attribute reads between them. A naive edge counter clocks about **32 times per scanline**.

Real MMC3 boards filter this; the counter only responds to an edge after A12 has been low for a while.
Mesen models it as an `A12Watcher` with a minimum low time, and nessy now does the same: a rising edge
only counts if A12 stayed low for **more than 10 PPU dots**. The PPU tells the mapper its running dot
count before each CHR fetch and each `$2006` bus change, through an optional `a12Cycler` interface, so
the mapper can measure the low stretch itself.

Two more details make the count exact. The empty sprite slots still fetch from the sprite pattern table
every scanline, so A12 toggles even when no sprites are in range. And sprite fetching runs on **every**
rendering scanline, including line 239, whose fetches are for an off-screen line 240. The result is
exactly **241 A12 clocks per frame**, which is the number `mmc3_test` 2 sub-test 7 checks
("Counter should be clocked 241 times in PPU frame"). The naive edge counter had regressed that
sub-test; the filter brought it back.

At the end of phase 4, `mmc3_test` 1, 2, 3 and 5 passed. Tests 4 and 6 were still skipped.

## mmc3_test 4 and 6: two wrong theories

I was wrong about why twice, and the annoying part is that both theories sounded right.

**Theory 1: the deferred `$2006` v-update.** On real hardware, the second `$2006` write takes a few
PPU cycles to reach `v`, and Mesen models that delay. It was even written down as the known gap in the
v0.8 notes. I ported it, neither test moved, and it broke the `mmc3-split` demo, so it got reverted.

**Theory 2: the per-dot fetches over-clock A12.** Maybe the filter wasn't catching every extra edge.
To check, I added an env-gated logger inside the mapper's `clockA12` that printed every counted edge
with its scanline and dot. It showed exactly **one** filtered rise per scanline, so the timing was
correct and that theory was dead too.

The funny thing is that the trace that disproved theory 2 also contained both real causes. They were
sitting right there the whole time.

### Test 6 is about the chip, not timing

There are two MMC3 IRQ behaviors in real silicon. On **rev B** (Sharp, used in SMB3 and Mega Man 3),
clocking the counter while it's at zero with no reload pending reloads 0 and **fires** an IRQ. On
**rev A** (NEC, used in Crystalis and MMC6 boards), the same clock is **silent**. `mmc3_test` 5 tests
rev B; test 6 tests rev A. The trace's "spurious" IRQs in test 6 were rev-B fires on a counter stuck at
zero.

Here's the catch: the two test ROMs have **byte-identical iNES headers**: mapper 4, no submapper.
Nothing in the file format says which chip the board has. Mesen solves this with its game database,
which marks specific games as `MMC3A`. nessy does the same thing on a small scale: `NewMMC3` hashes
PRG‖CHR and looks the ROM up in a `mmc3RevAHashes` table. Then it turned out the rev-A rule itself had
an inverted condition. It now matches Mesen exactly: fire when `(count > 0 || reloadFlag) &&
newCount == 0`. Test 6 passed, and test 5 and the rev-B `mmc3-split` demo didn't change (#86).

### Test 4 is about one dot

Test 4 (scanline_timing #2) checks that "Scanline 0 IRQ should occur later when `$2000=$08`." Setting
`$2000=$08` moves sprite patterns to `$1000`, so the IRQ comes from the sprite fetch's A12 rise. This
test really is about the exact dot of that edge.

nessy fetched all eight sprites' pattern data in one batch at dot **257**, the start of the sprite
window. On a real 2C02, each sprite slot begins with two garbage nametable fetches at `$2xxx`, so the
first sprite **pattern** fetch, and the first A12 rise, happens at dot **261** (Mesen's
`LoadSpriteTileInfo`). nessy's edge was four dots early.

The fix was to run the batch at `spriteFetchDot = 261` (#87). The sprite data is still fetched all at
once, because the renderer doesn't read it until the next scanline anyway; only the dot of the A12 edge
is observable. Spreading the eight sprite fetches across 257–320 would be more faithful, but no test or
game can see the difference, so it isn't done. Moving the edge shifted the `mmc3-split` demo's IRQ
split down about one row, which is more accurate, and its golden was regenerated.

With that, the whole Blargg `mmc3_test` suite passed. Both wrong theories are written up in the repo's
`CLAUDE.md`, with the evidence that ruled them out, so nobody spends a week on them again (#85).

## A sprite-overflow "hang" (#88)

`sprite_overflow_tests/1.Basics` had been listed as hanging during init. The harness waited 600 frames
for a `$6000` status that never came and timed out.

It wasn't a hang at all. That ROM is from an older generation with **no `$6000` status shell**: it reports
with on-screen text and APU beeps, then parks in a tight self-loop. It had run fine and reported failure
at **sub-test 7**, which sets `$2001=$08`: background rendering on, sprites off.

The bug turned out to be a plain old early return. `prepareSpritesFor` returned as soon as the sprite-show bit (`$2001` bit 4)
was clear, **before** calling `evaluateSpriteOverflow`. On a real 2C02, sprite evaluation, and the
overflow flag it sets, runs whenever rendering is enabled, meaning **either** background or sprites.
The fix moved the overflow evaluation above the early return. Sprite pattern fetches are still skipped
when sprites are hidden; only the evaluation runs.

To grade it, the harness gained `runParkedResult`: run until the CPU parks in its self-loop, then read
the result byte at `$F8` (1 means passed, anything else is the number of the sub-test that failed). That
was the second grading path, and the [knownFail post][accuracy-post] picks up from there with the other
three to get to 8/8.

## How MMC5 talks to the PPU (#67–#71)

MMC5 (Castlevania III US) is the most capable cartridge chip Nintendo shipped, and that capability comes
with a bill: most of what makes
it capable needs the PPU and the cartridge to talk far more than the old `Cartridge` interface allowed.
That interface was bank reads plus a static `Mirroring()`. MMC5 needs:

- each of the four nametable quadrants routed separately to CIRAM, ExRAM, or a fill tile;
- an in-frame scanline IRQ, so it has to know where rendering is;
- separate CHR banks for 8×16 sprites and the background, so it has to know which one the PPU is
  fetching for;
- extended-attribute mode, where every background tile takes its own CHR bank and palette from ExRAM.

I didn't want to just bolt all of that onto `Cartridge`, because it would have meant every mapper implementing methods that only one of
them uses. Instead, the PPU type-asserts its cartridge against **small optional interfaces**, one per
capability:

| Interface | What the PPU asks | Phase |
|---|---|---|
| `nametableMapper` | where does this quadrant's nametable byte come from? | 2a (#67) |
| `scanlineNotifier` | a new rendered scanline started | 2b (#68) |
| `chrContext` | the next CHR fetch is for sprites / background | 2c (#69) |
| `extAttrMapper` | the extended attribute for this tile | 2d (#70) |

A cartridge that doesn't implement one is simply never asked. The `cart` package still doesn't import
the PPU, and NROM pays nothing for MMC5's features. Expansion audio (two pulse channels and PCM,
#71) attaches through a `cart.MMC5AudioSink`, the same way VRC6, Sunsoft 5B and VRC7 audio already did.

This seam is also why phase 4 of the per-dot rewrite went smoothly for MMC5. The extended-attribute
lookup and the CHR context became two calls inside the per-dot background fetch rather than special
cases in a batched loop. The pattern is now the template for any future mapper that needs to know what
the PPU is doing. The end-to-end MMC5 gate came later, as the `mmc5test_v2` screen golden in the
[knownFail post][accuracy-post].

## Fin

The per-dot rewrite is the piece of the road to v1.0 that I'm the most happy with, mostly because it
replaced the center of the PPU without turning into a long debugging session. It took writing this post
for me to notice how much of that came down to process rather than cleverness, and how much time the
wrong theories cost compared to the fixes themselves.

If there is anything to take away from this, it's to run the old and new implementations side by side
and require identical output, because then the only differences are the ones you decided on, like the
8-sprite limit. Getting more realistic can also make things worse before they get better: real per-dot
fetches were more accurate than the batched path and immediately broke MMC3, because a real chip depends
on a filter the fake never needed, so when a more faithful model regresses a test, look for the hardware
behavior the old shortcut was hiding. Instrument before theorizing; a small env-gated trace in the mapper
killed the second theory in a single run and contained both real answers, and writing it first would have
skipped both detours. Write down the theories that failed, with the evidence, since that's the only way
they stay dead (mine are in `CLAUDE.md`). Finally, a "hang" in the harness is a claim about the harness
too. `sprite_overflow` never hung; the harness just didn't know how that ROM reports, and reading what the
ROM was actually doing turned a mystery into a one-line fix and a new grader.

Onward.

[nessy-repo]: https://github.com/nkane/nessy
[v08-post]: /posts/2026-08-01-nessy-an-nes-emulator-on-chippy/
[accuracy-post]: /posts/2026-08-15-nessy-road-to-v1-clearing-the-knownfail-list/
[shipping-post]: /posts/2026-08-29-nessy-road-to-v1-shipping-an-emulator/
