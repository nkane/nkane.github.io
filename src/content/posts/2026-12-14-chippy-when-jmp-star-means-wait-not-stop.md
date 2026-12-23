---
title: "Chippy: When jmp * Means \"Wait\", Not \"Stop\""
description: "Chippy treats an instruction that jumps to itself as the end of the program. That's right for test ROMs and wrong for interrupt-driven firmware, where jmp * is the idle loop. How I chose who gets to decide, and why the obvious automatic signal would have made every finished test ROM spin forever."
pubDate: 2026-12-14
tags: ["engineering", "6502", "65816", "emulator", "peripherals", "interrupts", "go"]
---

# One instruction, two meanings

This one started as a workaround in a demo that I didn't like looking at, and it turned into a question about who actually gets to decide what an instruction means. On a 6502, `jmp *` (an absolute jump to its own address, `4C lo hi`) does nothing forever. Programs write it for two very different reasons.

**"I'm done."** Test ROMs end this way. Klaus Dormann's functional test finishes on a `jmp *` at a known success address, and every failing subtest traps on its own `jmp *` somewhere else. A harness watches for PC not moving and reads the address to tell pass from fail.

**"I'm waiting."** Interrupt-driven firmware idles this way. Ben Eater's breadboard 6502 programs, most SBC monitors and plenty of games set up a timer or a UART, enable interrupts, and park the main line:

```asm
        cli
idle:   jmp idle        ; the IRQ handler does all the work
```

The CPU really does execute that `jmp` over and over, 3 cycles each time, and an interrupt arrives between two of them.

Chippy has always picked the first meaning, and for a long time that was fine. Since the earliest versions, `Step` marks the CPU `Halted` when an instruction leaves PC on its own opcode. The TUI shows "halted (press R to reset)", the run loops stop, and test harnesses get a clean end signal. (The NES core is exempt; NES games idle in `jmp *` waiting for the vblank NMI, and halting them froze the PPU, which got fixed long ago.)

# Why it started to matter

Until v1.13, chippy had no peripheral that could interrupt on its own, so "waiting" and "done" looked the same in practice. Then v1.13 added the 6522 VIA, whose Timer 1 raises an IRQ every N cycles, and [fixed the clock](/posts/2026-12-11-chippy-wai-should-wait-not-halt/) so every elapsed cycle reaches the peripherals. That fix also made a halted `Step` elapse *zero* cycles, which is correct: a halted CPU isn't running.

Put those together with a Ben Eater style program and, well, nothing happens. The `jmp *` halts the CPU, the halted CPU ticks nothing, the VIA timer never counts down, the IRQ never fires, and the debugger reports a halt on a program that's doing exactly what it was written to do.

The v1.13 VIA demo dodged it with `nop / jmp idle`, a two-instruction loop the heuristic doesn't recognize. That's a workaround in a demo whose whole point is to show the canonical pattern, which is a bit like a cooking show that quietly orders takeout. Issue #551 was about removing it.

# Who decides?

The real question is: how does the emulator know which meaning a given `jmp *` has? The issue listed three options, and I added a fourth while looking at the code.

**Halt, but keep ticking.** Leave `Halted` set, burn the `jmp`'s cycles anyway, and have run loops continue through a self-jump halt if a peripheral is attached. That splits `Halted` into "stopped" and "stopped but running," and every run loop (TUI, DAP server, WASM playground, the example generators) would need to learn the second rule. The flag would stop meaning what its name says.

**A user switch.** Something like `:halt-on-selfjump off`. Correct, but you'd only find it after you'd already hit the bug and wondered why your timer program "halted."

**Infer it from the bus.** The CPU knows whether its bus is a `Ticker` (something that wants cycle counts). If it is, a peripheral might interrupt, so don't halt. This one looks clever; however, it's wrong. In the TUI the bus chain is CPU → `WBus` (watchpoints) → `MMIO` → RAM, and both `WBus` and `MMIO` implement `Ticker` whether or not any peripheral is attached. So *every* program in the TUI would skip the halt, and every finished test ROM would spin forever at 100% CPU with a running status. It also gets the ACIA wrong: the 6551's receive interrupt is driven by the user typing, not by time, so it never needs ticks to interrupt but still makes `jmp *` an idle loop.

**Let the host say so.** Whoever builds the machine knows whether something that can raise an IRQ is wired in. In chippy that's `cmd/chippy/main.go`, and it knows exactly: `-via` or `-acia` was passed, or it wasn't.

I went with the last one, since the host is the only piece that actually knows.

# The change

One exported field on the CPU:

```go
// SelfJumpIdles makes a self-jump (`loop: jmp loop`) an idle loop instead
// of a halt while interrupts are enabled (FlagI clear) ...
SelfJumpIdles bool
```

and one more condition on the existing check:

```go
if c.PC == startPC && c.Variant != VariantNES && !c.selfJumpIdle() {
    c.Halted = true
}

func (c *CPU) selfJumpIdle() bool {
    return c.SelfJumpIdles && c.P&FlagI == 0
}
```

The 65816 core's own copy of the heuristic gets the same condition. The host side is one line:

```go
c.SelfJumpIdles = acia != nil || via != nil
```

What I like about this is what it *doesn't* add. There's no new CPU state. When the halt is skipped, the CPU is just a CPU sitting on a `jmp`: the next `Step` executes it again, it costs its real 3 cycles, those cycles go to the VIA through the normal tick path, and when the timer fires the IRQ is recognized at the next instruction boundary like any other. The handler runs, `RTI` returns to the `jmp`, and the loop carries on. That's what the hardware does, so there was nothing new to model.

Compare WAI, which [needed](/posts/2026-12-11-chippy-wai-should-wait-not-halt/) a dedicated `Waiting` state because the chip genuinely stops fetching instructions. `jmp *` never stops fetching; chippy was just declining to let it continue.

The check only runs when PC didn't move, so the hot path doesn't change and the perf gate didn't notice.

# The two edges

**Interrupts disabled.** `sei` followed by `jmp *` can't be woken by an IRQ. Only NMI could leave it, and no chippy host wires an NMI source. So with FlagI set it still halts, peripherals or not. That also keeps "the program crashed into a `jmp *` with interrupts off" visible as a halt.

**A test ROM run with a peripheral attached.** If you load a ROM that ends on `jmp *` with interrupts enabled *and* pass `-via`, it will now free-run on its final `jmp` instead of stopping. That's the price of this design, and I think it's the right way round: if you wired a VIA, you're telling chippy that interrupts can arrive. To make it visible, the status line after a step now says:

```
idle loop at $801F: waiting for interrupt (clock running)
```

which mirrors the `WAI at $XXXX: waiting for interrupt` line from v1.13. `r` or a breakpoint stops it.

Everything that relies on the old behavior leaves the flag off: the Klaus, AllSuiteA and Lorenz harnesses, DAP launch, the WASM playground, and a plain `chippy -rom foo.bin`. They all still pass, and their traps still halt.

# Tests and the demo

I wanted a test pinning each case:

- default: a self-jump halts;
- `SelfJumpIdles` with FlagI clear: ten Steps, each returning 3 cycles, PC unchanged, never halted, 30 cycles at the ticker;
- FlagI set: halts anyway;
- the #551 scenario: a fake timer peripheral raises the IRQ after 20 ticked cycles; the handler runs, `RTI` lands back on the `jmp`, and the loop keeps idling;
- the 65816 core, both ways.

The end-to-end VIA test now uses a real `peripheral.VIA` in free-run mode and an idle loop that's just `4C 15 80`, and expects about ten Timer 1 interrupts in 1,100 cycles.

The `via_timer` demo drops its `nop`. Its source comment used to explain the workaround; now it explains why `jmp *` works. The generator that builds it still runs the program for five timer periods and checks for five `*` characters and a port B count of five before writing the `.bin`.

The decision went into a new ADR, 0017, the first entry for v1.14.0, with the rejected options written down. The bus-inference idea is the one I'd most likely reach for again in six months, so it's worth recording why it doesn't work.

The PR is [chippy#562](https://github.com/nkane/chippy/pull/562), closing #551.

# Fin

I was pretty happy with how small this ended up being. The fix is one field, one condition and one line in the host, and when the halt is skipped there's nothing new to model, because the CPU is just doing what the hardware does.

If there is anything to take away from this, it's that when one instruction can mean two things, the decision belongs to whoever actually knows the answer, which here is the code that builds the machine and knows whether anything can raise an IRQ. The clever automatic signal from the bus would have made every finished test ROM spin forever, so it's worth writing down why a tempting option fails, not just which one won. Keep the safe edges, and make the new behavior visible so nobody has to guess why the clock is still running.
