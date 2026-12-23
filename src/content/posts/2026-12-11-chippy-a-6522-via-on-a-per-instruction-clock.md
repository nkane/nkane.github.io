---
title: "Chippy: A 6522 VIA on a Per-Instruction Clock"
description: "Adding the 6522 Versatile Interface Adapter to chippy: cycle-exact timers driven by a clock that only ticks once per instruction, an interrupt line shared with the ACIA, a debugger view that must not acknowledge interrupts, and the doc comment that turned out to be wrong about when the clock ticks."
pubDate: 2026-12-11
tags: ["engineering", "6502", "emulator", "peripherals", "via", "accuracy", "go"]
---

# The chip every 6502 machine has

A CPU on its own is a pretty lonely thing. It can add, branch and push to the stack all day, but it can't
blink an LED or tell you how much time has passed, and that's the part of chippy I've been itching to get
to. The 6502 and 65816 CPU cores are done. All four variants are validated against the [Tom Harte][tom-harte-tests]
corpus, and the [v1.12 post][v1.12-post] closed out the 65816's interrupt model. So the current epic,
[chippy#529][epic-529], is finally about what chippy can *run* rather than how exactly it runs it: the real I/O chips
that 6502 machines were built around.

The first of those was the 6551 ACIA, the serial UART that gives a Ben Eater kit its console. The second is
the one that turns up everywhere else: the **6522 VIA** (Versatile Interface Adapter). There's one on Apple II
expansion cards and in the BBC Micro, two in a VIC-20, and one on the Ben Eater breadboard driving the LCD and
LEDs. It has two 8-bit parallel ports, two 16-bit timers, a shift register, four handshake/control lines and an
interrupt controller, all behind sixteen registers.

This landed as two PRs, split the same way the ACIA was: the peripheral core in [chippy#543][pr-543], and the
CLI/TUI wiring plus a demo in [chippy#546][pr-546].

## The VIA is a clock, not a register file

The ACIA was easy to model, because it's mostly passive. A byte written to its DATA register goes to the
transmit sink; a byte arriving from the host goes into a queue; the CPU polls or takes an interrupt. Nothing
happens *between* register accesses.

The VIA is the complete opposite; its whole reason to exist is time. Timer 1 counts down every Φ2 cycle and fires an
interrupt when it passes zero. In free-run mode it reloads and does it again, forever, and can toggle the PB7
pin each time, which is how a 6502 makes a square wave without spending CPU on it. Timer 2 counts cycles too,
or counts pulses on PB6. The shift register clocks bits out of CB2 at a rate derived from Φ2 or from Timer 2.
A VIA model with no notion of elapsed time is just sixteen bytes of RAM.

So the first question was: where does time even come from?

## A clock that ticks once per instruction

On the NES path, chippy has a true per-cycle interleave. Every bus access advances the PPU, APU and cartridge by
one CPU cycle, because NES games depend on reading the PPU at an exact dot. That machinery is gated to the
2A03 variant; it costs real speed, and nothing else in-tree has needed it.

For everything else there's a cheaper seam, `cpu.Ticker`:

```go
type Ticker interface {
	Tick(cycles int)
}
```

After each instruction, `Step` hands the bus the number of cycles that instruction took. `MMIO.Tick` fans that
out to every registered peripheral that implements `Ticker`, and the TUI's `WBus` wrapper forwards it to the
MMIO it wraps. So a peripheral finds out about time in chunks, kind of like someone yelling updates from the next room: "7 cycles just passed", "2 cycles just passed".

The VIA implements `Tick` by running its own one-cycle step in a loop:

```go
func (v *VIA) Tick(cycles int) {
	for range cycles {
		v.cycle()
	}
}
```

That gives a useful split. **The counters are cycle-exact**: Timer 1 loaded with N counts N, N−1, …, 0, then
$FFFF, and that pass through zero is the timeout, so the interrupt flag goes up on the (N+1)th cycle. In
free-run mode the counter reloads from the latch on the following cycle, giving the datasheet's period of N+2.
What's *not* exact is when the CPU can observe it; a register read lands at the end of an instruction, not at
the exact cycle inside it. For a timer that's driving an interrupt that's fine, though, because the CPU only
recognizes interrupts at instruction boundaries anyway.

I didn't want to eyeball any of this, so the tests pin the boundaries: load Timer 1 with 10, tick 10 cycles and check that
nothing fired, tick one more and check that it did. Free-run with a latch of 4 must fire exactly three times in
18 cycles, with PB7 toggling high, low, high.

## Sharing one interrupt line

The 6502 has one IRQ pin, and in a real machine every device that can interrupt pulls it low through an
open-collector output, so the line is a wired-OR. Chippy models that as named sources on the CPU:
`AssertIRQSource(name)` and `ClearIRQSource(name)`, with the line low while any source holds it.

The ACIA work had already added a small interface so a peripheral can drive that line without the `peripheral`
package importing `cpu`:

```go
type IRQSink interface {
	AssertIRQSource(src string)
	ClearIRQSource(src string)
}
```

`*cpu.CPU` satisfies it structurally, so there's no import cycle. The VIA reuses it with one change: the
source name includes the base address (`via@$6000`), because a VIC-20 has two VIAs and each one needs to hold
and release the line independently. After any change to the interrupt flag register (IFR) or the enable
register (IER), the VIA recomputes `IFR & IER` and asserts or clears its source. A flag that sets while its
interrupt is disabled just sits in IFR, and enabling it later raises the line immediately, which is how the
real chip behaves.

## A debugger must not acknowledge interrupts

On the VIA, reading a register can change state. Reading T1C-L clears the Timer 1 interrupt flag; that's how a
handler acknowledges the timer. Reading port A clears the CA1 and CA2 flags. Reading the shift register starts a
new 8-bit transfer.

That's a nasty trap for a debugger. If the memory panel or a register dump used the normal `Read` path, merely
*looking* at $6004 would acknowledge a pending timer interrupt, and the program would behave differently
depending on whether the panel happened to be showing that address.

Luckily, chippy already has an answer for this from the NES days: the `Peeker` interface, a side-effect-free read that
inspectors use instead of `Read`. The VIA implements `Peek` for all sixteen registers, and the new `:via` TUI
command uses only that:

```
VIA $6000  PA=00/00 PB=05/FF  T1=8A3C(LC350) T2=FFFF  SR=00 ACR=40 PCR=00  IFR=00 IER=C0
```

You can run `:via` as often as you want without touching the program's state.

## What's modeled, and what isn't

The core covers the whole register file. Ports A and B go through their data-direction registers: output bits
come from the output register, and input bits come from pins the host drives with `SetPortAInput` and
`SetPortBInput`. Timer 1 does one-shot and free-run with PB7 output; Timer 2 does one-shot and PB6 pulse
counting. The shift register supports all eight ACR modes, clocked by Φ2, Timer 2 or an external CB1 edge, with
data on CB2. CA1 and CB1 raise edge interrupts on the edge the PCR selects, and CA2 and CB2 support input,
handshake, pulse and manual-output modes. A fixed 23-byte snapshot lets the VIA ride along in the reverse-step
ring.

To be clear, there are two things I'm explicit about not having:

- **Input latching** (ACR bits 0–1). On the real chip, port reads can be latched on a CA1/CB1 edge. Chippy's
  port reads always return the live pins.
- **Validated shift-register rates.** The Φ2 and Timer 2 shift rates are the datasheet's nominal ones (one bit
  per 2 cycles for Φ2, one bit per 2·(T2 latch low + 2) for Timer 2). Unlike the CPU cores, there's no test
  corpus behind them yet, so the ADR says so rather than implying silicon accuracy.

## The doc comment that was wrong

This is the part of the work that surprised me. While reading `Step` to confirm where `Tick` gets called,
I found a mismatch between the documentation and the code. The `Ticker` doc comment says `Step` ticks the bus after every instruction "with the cycle delta that
just elapsed (base + extras + page-cross + any interrupt-service cycles)". The code only calls `Tick` on one
path, after a 6502/65C02 opcode executes:

```go
} else if c.busTicker != nil {
	c.busTicker.Tick(cycles)
}
```

The other paths return before reaching it:

- **Interrupt service** (IRQ, NMI, ABORT) returns early, so the 7 cycles of interrupt entry never reach the
  peripherals.
- **The 65816** executes through its own interpreter and never calls `Tick` at all.
- **A halted CPU** returns 0 cycles. That includes a CPU waiting in `WAI`.

The last one matters the most. The classic way to wait for a timer on a 65C02 is `WAI`: halt until an interrupt
arrives. In chippy, a halted CPU doesn't tick, so the timer never advances, so the interrupt never arrives, so
the CPU never wakes, and the program just hangs forever. Not ideal.

None of this showed up before because no peripheral cared about elapsed time, and the VIA is the first one
that does. I didn't
fold the fix into the VIA PRs, because it's a change to the core `Step` loop, which needs its own performance
check and has its own edge cases (the TUI treats a halted CPU specially). It's [chippy#542][issue-542], next up.
In the meantime, the VIA timers drift by about seven cycles for each interrupt they cause, and the ADR records
the gap.

## Wiring it in, and a demo that can't use `WAI`

[chippy#546][pr-546] makes the VIA usable from the command line:

```
go run example/gen_via_timer.go
chippy -rom example/via_timer.bin -via '$6000' -run-on-start
```

`-via $BASE` registers the VIA on the MMIO bus and connects its interrupt to the CPU. No other plumbing was
needed for time: the binary's bus chain (CPU → WBus → MMIO) already forwards `Tick`, so the timers run under
single-step, run and free-run as they are. The TUI keeps a reference for the rewind snapshot and for `:via`.

The demo puts Timer 1 in free-run mode with a latch of 50,000. Each interrupt prints `*` to the text output at
$F001 and increments port B, the way a Ben Eater LED counter works. Its idle loop is deliberately a little clumsy:

```
idle:
        nop
        jmp     idle
```

Either of the obvious alternatives would hang. `wai` stops the clock, because of #542. `jmp *` (a jump to
itself) trips chippy's halt heuristic: the debugger treats an instruction that jumps to itself as "the program
has finished", which halts the CPU and stops the clock just like `WAI` does. A `nop` in front of the jump keeps
the loop moving.

Like the ACIA's serial echo demo, the binary is produced by a small Go program that hand-assembles the bytes
and then *runs them* on chippy's own CPU before writing the file. It runs for five and a half timer periods and
checks that exactly five `*` came out and port B reads 5. That self-check earned its keep before it ever got to
the timer, too: the generator also asserts the program's byte layout, and my first count of the interrupt handler's
length was off by one. It failed with `layout drift: program is 49 bytes` rather than silently pointing the IRQ
vector one byte into the wrong instruction.

## Where this leaves epic #529

So, the two common 6502 I/O chips are in: the ACIA for serial and the VIA for ports and timers. Both are off by
default and enabled with a flag, so nothing changes for programs that don't ask for them. Next is #542, so the
clock reaches peripherals on every path and `WAI` works as a way to wait for a timer. After that, the epic's
remaining items are the larger 65816 accuracy work: a per-cycle bus for the 65816, and a program-level
functional test suite.

# Fin

The timers themselves were the easy part. It took wiring a time-sensitive peripheral to the core for me to
notice that the `Ticker` doc comment promised something the code never did.

If there is anything to take away from this, it's that the first consumer of a seam is the real test of
it. The `Ticker` contract looked fine because nothing depended on it, and the VIA found three paths where
time silently stops. Making the counters cycle-exact while accepting instruction-level
visibility was a trade I'm comfortable with, since the CPU only sees interrupts at instruction boundaries
anyway, but it only works if the clock reaches the peripheral on every path, which is why #542 is next.
Reads with side effects need a separate inspector path, or the debugger starts changing the program it's
watching. And a generator that runs its own output before writing it pays for itself, even if the first
thing it catches is my own off-by-one.

Onward.

[chippy-repo]: https://github.com/nkane/chippy
[tom-harte-tests]: https://github.com/TomHarte/ProcessorTests
[v1.12-post]: /posts/2026-10-10-chippy-v1.12-bank-navigation-and-interrupt-timing/
[epic-529]: https://github.com/nkane/chippy/issues/529
[pr-543]: https://github.com/nkane/chippy/pull/543
[pr-546]: https://github.com/nkane/chippy/pull/546
[issue-542]: https://github.com/nkane/chippy/issues/542
