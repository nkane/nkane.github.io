---
title: "Chippy: WAI Should Wait, Not Halt"
description: "Fixing the clock gaps the 6522 VIA exposed in chippy: interrupt service, the 65816 and WAI never ticked peripherals, and WAI was modeled as a halt, so a program waiting on a timer could never wake. The fix adds a Waiting state, one inlined tick helper, and a benchmark that ruled out the cleaner design."
pubDate: 2026-12-11
tags: ["engineering", "6502", "65816", "emulator", "peripherals", "accuracy", "performance", "go"]
---

# A bug that needed a clock to show up

The [previous post][via-post] ended on a mismatch I couldn't leave alone. Chippy's `cpu.Ticker` is how peripherals find
out time has passed: after each instruction, `Step` hands the bus the number of cycles it took. Its doc comment
promised that delta covered "any interrupt-service cycles"; however, the code only ticked on one path, after a
6502/65C02 opcode. Three other paths returned before ever reaching it:

- **Interrupt service.** Taking an IRQ, NMI or ABORT is a 7-cycle `Step` of its own (8 on a native-mode
  65816), and it returned early.
- **The 65816.** It runs through its own interpreter, `step816`, which never ticked at all.
- **WAI.** The 65C02's "wait for interrupt" instruction was modeled as a halt, and a halted `Step` returns 0
  cycles.

None of this mattered until chippy had a peripheral that cared about time. The 6522 VIA is the first, and it
made all three gaps real: timers drifting about seven cycles every time they caused an interrupt, timers frozen
on the 65816, and the worst one, a program that waits on a timer with `WAI` hanging forever. That's
[chippy#542][issue-542], fixed in [chippy#548][pr-548].

## Ticking alone wasn't enough

The first two gaps are mechanical: tick on those paths too. WAI looked like the same fix, "tick one cycle per
`Step` while halted", right up until I looked at who reads `Halted`.

In chippy, `Halted` means "this program has stopped." It's set by `STP`, by a self-jump (`jmp *`, which the
debugger treats as "the program is done"), and by `WAI`. The TUI checks it before stepping and stops a free run
when it goes true:

```go
case "r":
	if m.CPU.Halted {
		m.Status = "halted (press R to reset)"
		break
	}
```

The DAP server's run loop stops on it too, and the WASM playground's loop is `for !c.Halted { c.Step() }`.

So even with the CPU ticking while halted, a program that executed `WAI` would make the debugger stop calling
`Step` at all. The timer never gets the cycles, the interrupt never comes, and you're left staring at "halted
(press R to reset)" on a program that's only waiting. Not great.

The underlying problem is that `WAI` isn't a halt. On the real chip the clock keeps running; the CPU just
stops fetching instructions until an interrupt line goes active. Calling that "halted" was fine when nothing
else in the machine had a clock, but with a VIA on the bus it's just wrong.

## A Waiting state

WAI now sets a new exported field, `CPU.Waiting`, and leaves `Halted` alone:

```go
func opWAI(c *CPU, _ uint16, _ AddrMode) { c.Waiting = true }
```

In `Step`, once the interrupt checks have run, a waiting CPU burns one idle cycle and returns:

```go
if c.Waiting {
	c.Cycles++
	return c.tickBus(1)
}
if c.Halted {
	return 0
}
```

Servicing an IRQ, NMI or ABORT clears `Waiting`, the same way it already cleared `Halted`. I kept the existing
quirk too: if the IRQ line goes active while interrupts are masked (I flag set), `WAI` still wakes, and execution
falls through to the next instruction without running the handler. That's how 65C02 code polls an interrupt
source without taking the interrupt.

Because `Waiting` is a different field, nothing that checks `Halted` stops on it. Free-run in the TUI keeps
calling `Step`, each `Step` advances the clock by one cycle, the VIA timer counts down, its interrupt fires, and
the CPU wakes into the handler. If you single-step a waiting CPU, it tells you what's going on:

```
WAI at $8001: waiting for interrupt (clock running)
```

`Waiting` is also saved in the rewind snapshot and the save-state struct. The field is optional, so an older
save restores it as `false`.

## One tick site, and the benchmark that rejected it

For the ticking itself, the clean design seemed obvious: rename the body of `Step` to `step`, and make `Step` a
small wrapper that ticks whatever `step` returned.

```go
func (c *CPU) Step() int {
	n := c.step()
	if n > 0 && c.busTicker != nil && !c.nesCycle {
		c.busTicker.Tick(n)
	}
	return n
}
```

One place to tick, and impossible to miss a path. (The `!c.nesCycle` check is there because the NES path already
ticks inside every bus access, for the PPU's sake.)

`Step` is the hottest function in the emulator, though, so before keeping it I ran the benchmarks, five runs
each, before and after. The wrapper version came out about 8% slower on `BenchmarkStep_NMOS`, going from a
median of 10.29 ns per instruction to about 11.1. `step` is far too large for Go to inline, so the wrapper adds
a real function call to every instruction, and at 10 nanoseconds per instruction a call is a measurable share.

8% is inside chippy's perfgate tolerance (CI fails at 15% over the checked-in baseline), so it wouldn't have
broken anything. It was avoidable, though, so I tried the other shape: a tiny helper called at each return site
instead of one wrapped around all of them.

```go
func (c *CPU) tickBus(n int) int {
	if c.busTicker != nil && !c.nesCycle {
		c.busTicker.Tick(n)
	}
	return n
}
```

Each early return becomes `return c.tickBus(...)`. The compiler confirms the helper inlines
(`go build -gcflags=-m` reports `can inline (*CPU).tickBus`), so on the common opcode path there's no extra call
at all. The re-run put the medians at 10.54 ns/op for NMOS, 10.77 for CMOS and 11.35 with a ticker attached,
against 10.29, 10.32 and 11.02 before. That's run-to-run noise, not a regression.

The cost is exactly the thing the wrapper was supposed to prevent: five call sites, and a future early return in
`Step` could forget to tick. So the new tests cover each path, and a missed tick shows up. Interrupt service must
deliver exactly seven cycles to the ticker, two 65816 `NOP`s must deliver four, and a CPU sitting in `WAI` must
be woken by an IRQ raised from a ticked fake timer:

```go
func (b *irqAfterTicker) Tick(cycles int) {
	b.fakeTicker.Tick(cycles)
	if b.total >= b.after {
		b.cpu.AssertIRQSource("timer")
	}
}
```

That last test is the hang from #542 in miniature. Before the fix it loops until the test's guard runs out;
after, the CPU lands in the IRQ handler.

## Checking nothing else moved

Changing `Step` touches every CPU core, so beyond the normal test run I ran all the build-tagged accuracy
suites locally: Klaus Dormann's functional tests, the Wolfgang Lorenz suite, the Tom Harte state tests for the
6502, 65C02 and 65816, the perfgate, and the DAP integration tests. All green. WAI is one of the opcodes the
Harte tests already skip, since a "wait until something happens" instruction has no fixed end state, so the new
semantics don't conflict with the corpus.

The library-facing change is the part I want to be explicit about: after `WAI`, `Halted` is now false and
`Waiting` is true, and `Step` returns 1 per idle cycle instead of 0, so `Cycles` advances while the CPU waits,
just like the real clock does. nessy, the main downstream user, is unaffected because the NES's 2A03 has no `WAI`.

## What's still a halt

One related case I deliberately left alone: the self-jump heuristic. `jmp *` still marks the CPU halted and
stops the clock. That's a debugger convenience, since it's how the TUI notices a test ROM has finished and shows
"halted". But some programs also use `loop: jmp loop` as the idle loop while interrupts do the real work, and
in chippy those programs still won't see a timer interrupt. Whether the debugger heuristic or hardware
faithfulness should win there is a separate decision, so it stays out of this PR. The VIA demo sidesteps it with
`nop / jmp`.

## Fin

With #542 in, every cycle the CPU spends reaches the peripherals, and `WAI` finally does what its name says: it
waits. It's a little funny that the bug only became visible once the machine had something in it that cared about
time.

If there is anything to take away from this, it's that a flag can quietly mean two different things until a new
part of the system forces you to pick one; `Halted` was standing in for "stopped" and "waiting", and a VIA timer
was enough to pull those apart. It's also worth measuring the clean design before you keep it. The single wrapper
was the nicer shape on paper, but it cost about 8% on the hottest function in the emulator, and an inlined helper
plus a test per path got most of that safety back with no measurable cost.

[via-post]: /posts/2026-12-11-chippy-a-6522-via-on-a-per-instruction-clock/
[issue-542]: https://github.com/nkane/chippy/issues/542
[pr-548]: https://github.com/nkane/chippy/pull/548
