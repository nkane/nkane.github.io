---
title: "Chippy: A TUI Only Owns Half Its Colors"
description: "Chippy's demo GIFs never looked like chippy, because a terminal app picks its foreground colors and the terminal picks the rest. Two lines per VHS tape fixed the recordings, a semantic palette made four Catppuccin flavors one mapping, and a theme called \"default\" turned out to be a pointer."
pubDate: 2027-01-02
tags: ["engineering", "6502", "emulator", "go", "tui", "design"]
---

# The GIFs didn't look like the app

It's a small thing, but it bugged me way more than it probably should have that chippy's own demo GIFs looked
nothing like chippy.

The [v1.13 post](/posts/2026-12-11-chippy-v1.13-abort-acia-via-and-a-clock-that-reaches-them/) covered the Catppuccin
change in two paragraphs. It started with a complaint that I'd heard more than once: the demo GIFs in the README
didn't look like chippy did when you ran it. Same layout, same text, wrong colors.

The GIFs are rendered in CI by [VHS](https://github.com/charmbracelet/vhs) from tape files, little scripts that type
commands into a recorded terminal. Nothing about chippy was different under VHS. The terminal was the thing that changed. Working out why
took me through how terminal colors actually work, and the fix
([chippy#538](https://github.com/nkane/chippy/pull/538)) was two lines per tape plus a palette rewrite.

# Who picks which color

A terminal app doesn't control the whole screen's colors. It controls the colors it asks for, and the terminal
decides everything else:

- **The terminal owns** the background, the default text color, and the first 16 colors (the "ANSI" colors that
  programs refer to by number, like "red" or "bright blue"). Those come from the terminal's color scheme, which is why
  the same `ls` output looks different in every terminal.
- **The app owns** any color it names exactly: a 256-color index above 15, or a 24-bit hex value. Those come out the
  same everywhere the terminal supports them.

Chippy sets foreground colors for headings, registers, flags and labels, and background colors for a few things, like
the status bar and the highlighted line. It never paints the background of its panels. That's deliberate: a TUI
that fills the screen with its own background color fights the user's terminal, and looks wrong next to everything
else they have open. But it means the panel background, and any text drawn in the default color, belongs to whatever
terminal chippy is running in.

The tapes never set a terminal theme. So in every GIF, chippy's chosen colors were drawn on VHS's default background,
with VHS's default text color around them. On my terminal and yours, the same colors sat on a different background,
and the whole thing read differently.

The first fix was one line per tape:

```
Set Theme "Catppuccin Mocha"
```

That makes the recorded terminal's background and default colors match what chippy's new default theme was designed
for. I checked the theme name against VHS's own list of themes, because a misspelled theme is easy to miss when the
only symptom is a GIF that looks as wrong as before.

# How many colors the terminal says it has

The second half was color depth. Chippy's styles go through [lipgloss](https://github.com/charmbracelet/lipgloss),
which looks at the environment to decide what the terminal can display. If it thinks the terminal only does 256
colors, it converts every hex value to the nearest of the 256. That's the right behavior on a terminal that really
is limited, and the wrong one on a terminal that isn't but didn't say so. The signal it looks for is `COLORTERM`.

So the second line, in the hidden part of each tape before chippy launches:

```
Type "export COLORTERM=truecolor && ./chippy -rom example/count_to_ten.bin"
```

Without it, a theme defined in exact hex would have been recorded as its nearest 256-color neighbors. That's close,
but it's not the same, and "close but not the same" was the whole original complaint.

Both lines are needed. The theme fixes the colors chippy doesn't set. The environment variable fixes the colors it
does.

# One palette, four flavors

The other half of the PR replaced chippy's default colors with [Catppuccin](https://catppuccin.com), which comes in
four flavors: Mocha, Macchiato and Frappé (dark) and Latte (light). Chippy ships all four, using Catppuccin's
official hex values.

The way it does that is the part worth copying. Chippy's styles never name a color directly. They name a role: the
panel title, a register value, a set flag, a cleared flag, the status bar, a read watchpoint, a write watchpoint. A
`palette` holds one color per role, and one function maps Catppuccin's names onto those roles:

```go
func catppuccinPalette(c catppuccin) palette {
	return palette{
		useColor:   true,
		title:      c.mauve,
		reg:        c.blue,
		flagOn:     c.green,
		flagOff:    c.overlay0,
		help:       c.overlay1,
		label:      c.pink,
		dimAddr:    c.overlay1,
		curLineBg:  c.surface0,
		curLineFg:  c.yellow,
		statusBg:   c.mauve,
		statusFg:   c.crust,
		memBPRead:  c.blue,
		memBPWrite: c.red,
		memBPRW:    c.pink,
		memEditBg:  c.surface1,
		memEditFg:  c.yellow,
	}
}
```

Each flavor is a struct of eleven hex values. The mapping is written once. "Registers are blue" is a design
decision, made in one place, and it holds in all four flavors because Catppuccin's own blue changes between them and
chippy's mapping doesn't. Adding a fifth flavor would be eleven hex values and a `case`.

The roles approach also kept the old themes intact. The colorblind-friendly `protan` and `tritan` palettes, and
`mono`, are just other values for the same roles, and none of them had to change. `mono` drops color entirely and
keeps bold, italic and reverse video, and `NO_COLOR` in the environment forces it regardless of what you picked.

One thing roles can't fix: Latte is a light theme, and chippy doesn't paint its background. Latte's colors are
chosen for a light background. Run it in a dark terminal and the text colors are designed for a background you don't
have. That's the same rule as the GIFs, seen from the other side: pick the flavor that matches your terminal, because
chippy only brings half the colors.

# "default" was a pointer

Mocha became the new default. The old palette, high-saturation 256-color, survives as a theme called `neon`, and
`--theme neon` brings it back.

Here's the part I didn't think about at all until I sat down to write this post. Chippy saves your theme choice by name in its state
file. Before this change, the old palette's only name was `default`. So anyone who'd never picked a theme had
`default` saved, and anyone who'd picked the old look on purpose had `default` saved too, because there was nothing
else to pick. After the change, `default` means Mocha, and both groups got Mocha on their next launch.

For people who never chose, that's the intent. For anyone who'd chosen the old look explicitly, their saved choice
moved under them. Saving by name is the right design, and specific names like `mocha` or `protan` will mean the same
thing forever. But `default` isn't a specific name. It's a pointer to "whatever we ship," and saving a pointer means
following it when it moves. The v1.13 post said "a saved `:theme` choice keeps working because themes are still
stored by name." That's true for every name except the one most people had saved.

A related quiet spot: an unrecognized theme name falls back to the default without a message. `--theme mocah` gives
you Mocha, which happens to be what you meant. `--theme noen` also gives you Mocha, which isn't.
Both this and the saved-`default` question are filed as
[chippy#564](https://github.com/nkane/chippy/issues/564).

# What the tests can and can't see

The unit tests cover what can be asserted in Go: every name routes to the right palette, the default is Mocha, the
four flavors have different status-bar colors, `NO_COLOR` forces mono, and the theme round-trips through the state
file.

None of that checks the GIFs. In CI, the VHS step only checks that the tapes rendered without crashing. Whether the
colors in the recording are right was checked the way it always had been, by a person opening the GIF artifact and
looking at it. That's how this bug lived long enough to become a complaint in the first place: every GIF rendered successfully, and
every single one was the wrong color.

# Fin

What started as "the GIFs look wrong" ended up being a crash course in who actually owns which colors in a terminal.
The fix was two lines per tape and a palette rewrite, but the thing I'll remember is that a theme called `default`
is really a pointer, and changing where it points moves everyone holding it.

If there is anything to take away from this, it's to know which colors are yours; a TUI sets the colors it names,
and the terminal owns the background, the default text color and the 16 ANSI colors. Tell your color library what the
terminal can do, especially in recordings and CI, by setting `COLORTERM` yourself. Style by role instead of by
color, so themes become data. Give an old default a real name before you change it. And remember that a render that
didn't crash isn't the same as a render that's right; if what matters is how something looks, someone has to look.
