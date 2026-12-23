---
title: "Chippy: A Serial Port That Never Makes You Wait"
description: "A closer look at chippy's 6551 ACIA: reads that change state and the side-effect-free Peek the debugger needs, instant transmit, an interrupt line shared by name, an interface instead of an import (for a different reason than the PR gave), a serial log that rewinds, and a demo that checks itself before it's written."
pubDate: 2026-12-31
tags: ["engineering", "6502", "emulator", "go", "peripherals"]
---

# A console for the machine

When I built Ben Eater's 8-bit breadboard computer, the only way it could tell me anything was a row of LEDs and a
hex display. The 6551 is the chip that gives his 6502 kit something way better: a serial console, where the machine
can actually send you text and read what you type. So getting it into chippy felt like a pretty big step.

The [v1.13 post](/posts/2026-12-11-chippy-v1.13-abort-acia-via-and-a-clock-that-reaches-them/) gave the 6551 ACIA
three paragraphs. The 6522 VIA got [a post of its own](/posts/2026-12-11-chippy-a-6522-via-on-a-per-instruction-clock/),
and the ACIA deserves one too, because it's small enough to read in one sitting and every decision in it is a trade
you'll make in any device emulator.

The 6551 is a serial UART. On the Ben Eater 6502 kit it's the console: you type on a laptop, bytes arrive over a
serial cable, and the 6502 reads them. It landed in two PRs, the chip
([chippy#536](https://github.com/nkane/chippy/pull/536)) and the wiring into the binary
([chippy#539](https://github.com/nkane/chippy/pull/539)). The chip is four registers from a base address you pick:

| Offset | Register | Read | Write |
|---|---|---|---|
| 0 | DATA | next received byte | byte to transmit |
| 1 | STATUS | flags, and clears the interrupt | programmed reset |
| 2 | COMMAND | stored value | interrupt control, DTR, parity |
| 3 | CONTROL | stored value | baud, word length, stop bits |

Two of those reads change the chip's state. That's where most of the work went.

# Reads that change things

Reading DATA takes a byte off the receive queue. Reading STATUS clears the interrupt flag. Real hardware does both,
and a program depends on them: a receive loop polls STATUS until the "receive register full" bit (RDRF) is set,
then reads DATA to take the byte.

```go
case 0: // DATA — dequeue one RX byte
	var b byte
	if len(a.rxq) > 0 {
		b = a.rxq[0]
		a.rxq = a.rxq[1:]
	}
	if len(a.rxq) == 0 {
		a.clearIRQ()
	}
	return b
case 1: // STATUS — reading clears the IRQ flag
	s := a.status()
	a.clearIRQ()
	return s
```

The trouble is that the 6502 isn't the only thing reading this address. Chippy's memory pane shows every byte in
view, every frame. If the memory pane read DATA the way the CPU does, scrolling past `$5000` would eat whatever you'd
just typed, and the program would never see it. A debugger that changes how your program behaves just by looking at
it is honestly worse than having no debugger at all.

So the ACIA also implements `Peek`, chippy's side-effect-free debug read. It returns the same values without taking
the byte off the queue or clearing the interrupt:

```go
case 0:
	if len(a.rxq) > 0 {
		return a.rxq[0]
	}
	return 0
case 1:
	return a.status()
```

Every peripheral with read side effects has to answer the same question: which reads are the program's and which are
the observer's? Chippy answers it in the type system. Anything that shows memory to a person goes through `Peek`, and
only the CPU's bus goes through `Read`.

# Transmit is instant

A real 6551 at 19200 baud takes about half a millisecond to shift a byte out. While it's busy, the "transmit register
empty" bit (TDRE) is clear, and a well-behaved program waits for it before writing the next byte.

Chippy skips that. A byte written to DATA lands in the transmit buffer immediately, and TDRE always reads as set:

```go
func (a *ACIA) status() byte {
	s := byte(aciaStatusTDRE) // transmit always ready (instantaneous TX)
	if len(a.rxq) > 0 {
		s |= aciaStatusRDRF
	}
	if a.irqFlag {
		s |= aciaStatusIRQ
	}
	return s
}
```

Programs that poll TDRE never block, and programs that ignore it never lose a byte. The baud rate bits in CONTROL are
stored and read back, but they don't change anything. The cost is that a program can't use the serial port as a
clock: it can't time how long a byte took to send, and the chip never raises a transmit interrupt, because "the
transmitter just became ready" never happens when it's never busy. Both are written down in the chip's doc comment as
limitations, not left as surprises.

There's a happy little coincidence here. The WDC W65C51N, the part the Ben Eater kit uses, has a known erratum in its
transmit status, so programs written for that kit usually wait a fixed delay after each byte instead of polling
TDRE. Those programs run fine on chippy too. The delay just burns some cycles.

# One interrupt line, many holders

The 6502 has one IRQ pin, and on a real board several chips can pull it low at once. It's a wired-OR: the line stays
asserted until *every* chip lets go. Chippy models that with named sources on the CPU:

```go
func (c *CPU) AssertIRQSource(src string) {
	if c.irqSources == nil {
		c.irqSources = map[string]struct{}{}
	}
	c.irqSources[src] = struct{}{}
	c.irqLine = true
}

func (c *CPU) ClearIRQSource(src string) {
	delete(c.irqSources, src)
	c.irqLine = len(c.irqSources) > 0
}
```

The ACIA holds the source named `"acia"`. The VIA holds its own. If both have the line asserted and the ACIA's handler
clears its condition, the line stays low for the VIA. A single shared boolean would get that wrong: whichever
peripheral cleared last would hide the other's interrupt.

The line is level-sensitive, so getting *when* the ACIA lets go right matters as much as asserting it. Three rules
came straight from the datasheet's behavior:

- **Reading DATA releases the line only when the queue is empty.** If you paste ten characters, the interrupt stays
  asserted until the handler has read all ten. A handler that reads one byte per interrupt gets called again
  straight away, which is what you want.
- **Turning receive interrupts on with a byte already waiting raises one immediately.** Otherwise a byte that arrived
  while interrupts were off would sit there until the *next* byte came in.
- **Turning them off, or a programmed reset, releases the line.**

# An interface instead of an import

The ACIA has to call `AssertIRQSource` on the CPU. The obvious way is for the `peripheral` package to import `cpu`.
Instead it declares a two-method interface of its own:

```go
type IRQSink interface {
	AssertIRQSource(src string)
	ClearIRQSource(src string)
}
```

`*cpu.CPU` already has both methods, so it satisfies `IRQSink` without importing `peripheral` or saying anything
about it.

The PR gave the reason as avoiding an import cycle, and so did my v1.13 post. Checking the package graph for this
post, that isn't true: `cpu` doesn't import `peripheral`, so `peripheral` could import `cpu` today and still compile.
The real benefit is a different one. `peripheral` has no imports from the rest of chippy at all. A UART doesn't need
to know what a 6502 is, only that something will take an interrupt, so the chip can be tested with a four-line fake (the tests use exactly that)
and could drive anything that has those two methods. The interface keeps it that way. So the reason in the PR was
wrong; however, the decision itself was right, which I'll happily take.

The catch with implicit interfaces is that nothing checks the fit until something tries to use it. If someone
renamed `ClearIRQSource` in `cpu`, the ACIA would still compile, and only the wiring would break. So the one package
that imports both, `cmd/chippy`, carries a compile-time assertion:

```go
var _ peripheral.IRQSink = (*cpu.CPU)(nil)
```

That line costs nothing at runtime and turns a renamed method into a build error in the right place. The VIA, which
landed after the ACIA, drives its interrupt through the same interface.

# A serial log that rewinds

Chippy can [step backwards](/posts/2026-12-19-chippy-reverse-step-in-hundreds-of-bytes/), and every peripheral has to
put itself back too. The ACIA's snapshot is its two writable registers, the interrupt flag, the receive queue with a
length prefix, and then everything it has transmitted:

```go
out := []byte{a.command, a.control, irq, byte(len(a.rxq) >> 8), byte(len(a.rxq))}
out = append(out, a.rxq...)
out = append(out, a.tx...)
```

Including the transmit buffer means rewinding un-prints text. Step back over a `STA $5000` and the character it sent
disappears from the Serial pane. That's the behavior you'd expect from a time-travel debugger, and it only happens
because the output is part of the state rather than a side channel.

The ACIA joins the snapshot map keyed by its base address, so two ACIAs at different addresses would each restore
their own state.

# Wiring it in

The binary gets a `-acia $BASE` flag, off by default. `$5000` is the Ben Eater address. It sits next to chippy's
original Apple-1-style devices at `$F001` and `$F004`, and the TUI has to decide which one the Output pane shows:

```go
func (m Model) outputText() string {
	if m.TextOut != nil {
		return m.TextOut.String()
	}
	if m.ACIA != nil {
		return m.ACIA.TxString()
	}
	return ""
}
```

With only the ACIA wired, the pane is titled "Serial". In input mode (`i`), keystrokes go into the ACIA's receive
queue, and into the keyboard device as well when both are present.

# A demo that checks itself

The demo is an echo loop, `serial_echo`. It polls RDRF, reads the byte, waits for TDRE, and writes it back. Its
generator doesn't just write the binary. It first runs the program on chippy's own 6502 core with an ACIA attached,
queues `"Hello, 6551!"`, and checks that the same string comes out of the transmit side:

```go
for _, b := range []byte(want) {
	acia.Receive(b)
}
for steps := 0; steps < 100_000 && acia.RxPending() > 0; steps++ {
	c.Step()
}
```

If the echo doesn't match, no binary gets written. I really like this pattern, since a broken demo can't ship when
building it is the test.

There's one gap in that. The generator hand-assembles the program as a byte slice, and the annotated
`serial_echo.s` next to it is a second copy, written for people to read. The check runs the bytes, not the `.s`. If
someone edits the assembly and forgets the bytes, or the other way round, the demo still verifies, and the source
file you're reading no longer matches the binary you're running. The other demos are built from their `.s` files by
ca65, so this one is the odd one out. That's filed as
[chippy#563](https://github.com/nkane/chippy/issues/563).

# Fin

For a chip with four registers, the 6551 packed in a surprising number of decisions. Reads that change state needed a
separate read for the debugger, instant transmit needed its costs written down, and a shared interrupt line needed to
be a set instead of a flag. Writing this post also caught me repeating a reason for the interface that turned out
to not be true, which was a good reminder to check the why and not just the what.

If there is anything to take away from this, it's to separate the program's reads from the observer's, because any
device with read side effects needs a debug read that has none. Simplify timing on purpose, and write down what it
costs. Model a shared interrupt line as a set, since a wired-OR stays asserted until every holder lets go. Depend on
the two methods you actually need instead of the whole package that has them, and assert the fit with
`var _ Iface = (*T)(nil)` so a mismatch is a build error. Make output part of the snapshot so rewinding tells the
truth. And if you can, let the build be the test, as long as it's checking the same thing people read.
