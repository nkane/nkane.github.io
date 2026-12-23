---
title: "Chippy: Four Commands Tab Never Heard Of"
description: "Chippy's prompt had four working commands that Tab completion didn't know about, because the completion list and the command switch were two hand-kept lists. The fix is four strings; the guard is a test that parses the command switch with go/ast and fails if the lists drift again."
pubDate: 2026-12-12
tags: ["engineering", "6502", "emulator", "tui", "testing", "go"]
---

# Two lists that were supposed to agree

This one is small, but it bugged me more than its size deserves. Chippy's TUI has a `:` prompt. You type `:goto $8000`, `:bp main`, `:watch score word`, and so on. Pressing Tab completes the command name, and for commands that take an address it completes a symbol from the loaded cc65 `.dbg` file.

Two places in the code know which commands exist:

- `runCommand` in `internal/tui/prompt.go`, a `switch cmd { case "goto", "g": ... }` that actually runs them.
- `defaultVerbs` in `internal/tui/complete.go`, a plain `[]string` that Tab completes against.

The comment above `defaultVerbs` said "Kept in sync with the switch in runCommand." Nothing actually kept it in sync, except whoever was editing at the time remembering to.

# What drifted

After the v1.13.0 release I compared the two lists while filing follow-up tickets, and sure enough, four commands were in the switch and missing from the completion list:

| Command | Added for | What it does |
|---|---|---|
| `:bank` | 65816 bank-aware bus (v1.10) | pick the memory panel's bank |
| `:da` / `:disasm` | cross-bank disassembly (v1.12) | pin the disassembly view to `$XXXX`, `$BB:XXXX` or a symbol |
| `:abort` | 65816 ABORT (v1.13) | assert the ABORT line |

All four worked. You just had to know they existed, because typing `:da<Tab>` did nothing. The help modal listed them, so you could find them; however, completion is the part of a prompt you actually lean on.

Each of those PRs followed the docs rule: README, help modal, context doc, ADR. None of them touched `complete.go`, because nothing told them to. The comment was the only reminder, and it sat in a file the PRs never opened.

That became issue #554.

# The fix

The fix is four strings in `defaultVerbs`, plus one more line: `:da` and `:disasm` take a symbol (`:da main` works at runtime), so they also belong in `verbsTakingAddr`, the set of commands whose first argument completes against the symbol table. Now `:da m<Tab>` becomes `:da main`.

That would close the ticket, but it would leave the exact same trap sitting there for the next command. The real fix is making the drift fail CI.

# Making the switch the source of truth

There are a few ways to do that:

1. **One table drives both.** Replace the switch with a `map[string]handler` and derive completion from its keys. That's the "correct" design, but it rewrites a 300-line switch for a completion bug, and the switch reads fine as a switch.
2. **Generate `defaultVerbs` with `go generate`.** Another tool step for a list of 40 strings.
3. **A test that reads the switch.** Parse `prompt.go`, collect the case labels, compare against `defaultVerbs`.

I went with the test. It changes no runtime code, and Go makes it short because the parser ships in the standard library:

```go
fset := token.NewFileSet()
f, err := parser.ParseFile(fset, "prompt.go", nil, 0)
// find FuncDecl "runCommand", then the SwitchStmt whose tag is `cmd`
for _, c := range sw.Body.List {
    for _, e := range c.(*ast.CaseClause).List {
        lit, ok := e.(*ast.BasicLit)
        if !ok || lit.Kind != token.STRING {
            continue
        }
        v, _ := strconv.Unquote(lit.Value)
        cases[v] = true
    }
}
```

Then it checks both directions:

- every case label must be in `defaultVerbs` (the bug we had), and
- every entry in `defaultVerbs` must be a case label (so a renamed or removed command doesn't leave Tab offering a verb that answers "unknown command").

Two details keep it from being fragile:

- It only looks at the `switch` whose tag is the identifier `cmd`. `runCommand` has other switches inside its cases (subcommands like `:trace on`), and those labels aren't top-level verbs.
- It fails loudly if it finds zero case labels. If someone renames `runCommand` or the `cmd` variable, the test shouldn't pass silently by comparing an empty set to nothing.

The test runs from the package directory, so `"prompt.go"` resolves without any path juggling.

# Checking the guard guards

A drift test that passes on the fixed code doesn't prove much on its own, so I stashed the `complete.go` change and ran it against the old list:

```
--- FAIL: TestDefaultVerbs_MatchRunCommand (0.00s)
    runCommand handles "abort" but defaultVerbs lacks it
    runCommand handles "bank" but defaultVerbs lacks it
    runCommand handles "disasm" but defaultVerbs lacks it
    runCommand handles "da" but defaultVerbs lacks it
```

Exactly the four from the ticket and nothing else, which also confirmed there was no other drift hiding (no stale verbs in the completion list). With the fix restored it passes. A second small test covers `:da m<Tab>` and `:disasm m<Tab>` completing to `main`.

The comment above `defaultVerbs` now names the test instead of asking for discipline:

```go
// defaultVerbs is the static set of prompt commands. Kept in sync with the
// switch in runCommand (enforced by TestDefaultVerbs_MatchRunCommand).
```

The PR is [chippy#559](https://github.com/nkane/chippy/pull/559).

# Fin

If there is anything to take away from this, it's that a "keep X in sync with Y" comment is basically a to-do list for people who never read it. When the two lists live in the same repo and one of them is Go source, a `go/ast` test is usually a dozen lines and turns that comment into a build failure. It's cheaper than restructuring the code so the duplication can't exist, and in this case the restructure would have been the bigger risk. Just make sure you run the guard against the broken code first, so you know it actually guards something.
