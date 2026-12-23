---
title: "Chippy: Reverse-Step in Hundreds of Bytes"
description: "The first reverse-step in chippy copied all 64 KiB of RAM on every step, so it was switched off during free-run. A page-level copy-on-write write barrier cut a typical snapshot to a few hundred bytes and made rewind work across an unattended continue."
pubDate: 2026-12-19
tags: ["engineering", "6502", "emulator", "go", "debugger", "performance"]
---

# A feature with an asterisk

For a while, reverse-step in chippy came with an asterisk, and I never liked that asterisk. It has been in chippy since
May. You press `<` in the TUI (or your editor sends a DAP `stepBack`) and the CPU goes back one
instruction: registers, flags, cycle count, RAM, all of it. The first version,
[chippy#54](https://github.com/nkane/chippy/pull/54), worked by brute force. Before every step it captured a
`Snapshot` holding the register file and a full copy of RAM:

```go
type Snapshot struct {
	A, X, Y, SP, P byte
	PC             uint16
	// ...
	RAM [0x10000]byte
}
```

That's 64 KiB per step. For single-stepping it doesn't matter: you press a key, chippy copies 64 KiB, and nobody
notices. It matters a lot during free-run, when the CPU executes millions of instructions a second and each one
would copy the whole address space first. So #54 skipped it. The run loop called `CPU.Step()` directly instead of
the snapshotting wrapper, and the README said so: reverse-step covers single-stepping, not whole executions.

That's a real gap for a debugger. Think about it: the case where you most want to go backwards is "I hit continue, it ran into a
breakpoint, how did it get here?", which is exactly the case the asterisk excluded.

[chippy#66](https://github.com/nkane/chippy/issues/66) set the bar: free-run plus reverse-step end to end, and a
tight loop that produces a 1000-step ring has to stay under **1 MiB** of total snapshot memory. The full-copy
design needs 62.5 MiB for the same ring.

# The design I didn't build

The issue came with a sketch. Track dirty 256-byte pages between snapshots, store only the changed pages, and give
each snapshot a back-pointer to the previous one. To restore, walk the chain and materialize a full image.

It's a reasonable design; however, the issue's own risk list explains why I dropped it. Chains grow with every step, so
evicting the oldest entry from a fixed-size ring means merging it into its neighbor or repacking. Restoring an old
step means walking a long chain. And the bookkeeping is a lot more code than a 64 KiB `copy`.

The thing that clicked for me was that reverse-step never needs a full image. It only ever goes **one step back from the
current state**. You don't need to know what RAM looked like 200 steps ago, only what this step overwrote, so you
can put it back. That's an undo log, not a version history.

# Before-images, captured on first write

So the snapshot stores the **before-image** of each 256-byte page the step wrote to, and nothing else:

```go
// Pages: page-index → before-image of that 256-byte page.
Pages map[byte][256]byte
```

The capture happens in `RAM.Write` itself, as a write barrier:

```go
func (r *RAM) Write(addr uint16, v byte) {
	// ... freeze check ...
	if r.shadow != nil {
		page := byte(addr >> 8)
		if _, ok := r.shadow[page]; !ok {
			var img [256]byte
			base := int(page) << 8
			copy(img[:], r.Data[base:base+256])
			r.shadow[page] = img
		}
	}
	r.Data[addr] = v
}
```

The first write to a page in the current epoch copies that page as it was before the write. Later writes to the same
page in the same epoch see it's already captured and go straight to the store. Restore is the mirror image: copy each
saved page back over `Data`, set the registers, and you're done. No chain, no merging. Evicting the oldest ring entry is just
overwriting a slot, because no other snapshot depends on it.

A typical 6502 instruction writes zero or one bytes; the worst a normal instruction does is three (a `BRK` or an
interrupt pushing PC and P onto the stack). So a typical snapshot is zero or one pages: a few hundred bytes, plus
the registers. The pathological case, a step that writes to every page, collapses back to 64 KiB, which is no worse
than before.

# A protocol, not a method

The obvious API would be `snap := cpu.StepWithSnapshot()`. I didn't go that way, because a "step" isn't always one
instruction. Step-over on a `JSR` runs the whole subroutine. Run-to-line runs until the PC lands on a source line.
From the user's side each of those is one step, and one `<` should undo all of it.

So capture is two-phase and the caller drives it:

1. `snap := cpu.Snapshot(ram)` records registers before the step.
2. The caller fills in peripheral state.
3. `ram.ResetShadow()` starts a fresh epoch.
4. Run one instruction, or a whole sweep.
5. `snap.Pages = ram.TakeShadow()` claims every before-image the sweep produced.
6. `ring.Push(snap)`.

Because the barrier keeps only the **first** before-image per page, a 10,000-instruction subroutine that hammers the
same stack page still costs one page. The snapshot size depends on how many distinct pages the sweep touched, not on
how long it ran.

# Paying only when you rewind

A write barrier puts a map lookup on the hottest path in the emulator, every store the CPU makes. Chippy's test
harnesses (Klaus Dormann's functional test, the exhaustive decimal-mode test) run hundreds of millions of
instructions and never rewind anything, so it'd be silly to make them pay for it.

The shadow is opt-in. A fresh `RAM` has `shadow == nil`, and the barrier costs one nil check. Only the TUI and the
DAP server call `EnableShadow()`. `Load`, which copies a ROM image into memory, bypasses the barrier on purpose:
loading happens before any epoch exists, and a 32 KiB ROM load would otherwise become 128 pages of "undo" in the
first snapshot.

There's a test for the default, `TestSnapshotCoW_ShadowDisabledByDefault`, because "zero overhead unless enabled"
is the kind of promise that quietly stops being true.

# The acceptance test

The test for #66's budget runs a tiny loop that writes two different pages each iteration:

```asm
        ldx #$00
loop:   stx $0200
        inx
        stx $0300
        jmp loop
```

It takes 1000 snapshots through the full protocol and sums the page bytes. Two of every four instructions in the loop
touch one page each, so 1000 steps come to about 500 captured pages, roughly 125 KiB. The budget was 1 MiB; the old
design would have used 62.5 MiB. A second test stores across a page boundary and checks that both pages' before-images
are captured, because "first write to a page" is easy to get wrong when one instruction touches two.

With snapshots that cheap (not bad for a rewind feature), the TUI's `tickMsg` free-run loop and the DAP server's `runLoop` push a snapshot on
**every** step. Continue into a breakpoint, press `<`, and you walk back through the instructions that got you
there, up to the ring's 256 entries.

# The pieces around it

Two neighboring features fill in the rest of the picture.

Peripheral snapshots ([chippy#107](https://github.com/nkane/chippy/pull/107), merged just before this one) fill the
`Peripherals` map in step 2. Stepping back across a read from a keyboard register no longer leaves the keyboard
buffer out of sync with RAM.

The 256-entry ring is still only a few hundred steps of history. [Deep rewind](/posts/2026-07-04-chippy-v13-debugger-ux/),
which came later, adds a second ring of full-RAM keyframes every 4096 steps and replays forward from the nearest one;
that's how `:rewind 50000` works. Those keyframes are full 64 KiB copies on purpose. At one per 4096 steps the copy
is cheap, and the per-step delta ring still handles the last stretch of the replay.

The change is [chippy#108](https://github.com/nkane/chippy/pull/108), closing issue #66.

# Fin

Going from 64 KiB a step to a few hundred bytes, and getting rid of the asterisk on free-run, made this one of the
more satisfying changes in chippy for me, mostly because the win came from asking a smaller question rather than
writing cleverer code.

If there is anything to take away from this, it's to check what the operation actually needs before designing for
it. I almost built a version history when the feature only needed undo, and "one step back from now" needs
before-images, not a chain. It also pays to charge the cost to the operation that needs it; an opt-in barrier means
rewinding costs something and nothing else does. Finally, make the acceptance criterion a test, so "under 1 MiB for
1000 steps" from the issue became `TestSnapshotCoW_TightLoopRingFitsInMemoryBudget`, and the budget is checked on
every CI run.
