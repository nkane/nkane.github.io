---
title: "Chippy: Reverse-Step in Hundreds of Bytes"
description: "The first reverse-step in chippy copied all 64 KiB of RAM on every step, so it was switched off during free-run. A page-level copy-on-write write barrier cut a typical snapshot to a few hundred bytes and made rewind work across an unattended continue."
pubDate: 2026-12-19
tags: ["engineering", "6502", "emulator", "go", "debugger", "performance"]
---

