---
adr: 0040
title: Operate standalone through eight knobs and a computer keyboard
status: Proposed
date: 2026-09-13
owner: Codex
supersedes:
superseded-by:
depends-on: [0032, 0033, 0038, 0039]
tags: [esp32, input, display]
---

# ADR 0040 — Operate standalone through eight knobs and a computer keyboard

## Context

Six parameter pages and eight stable positions already exist. Firmware needs physical input and display adapters that preserve these musical actions without requiring a terminal host.

## Capability statement

The device boots independently and supports composition and performance through eight contextual knobs, a connected computer keyboard and a local display.

## User stories / scenarios

- As a musician, I want the capability above to behave predictably during a
  complete composition session, so I can rely on the instrument.
- As a maintainer, I want reproducible failure and success evidence, so platform
  limits and unfinished behavior are visible before release.

## Acceptance criteria

1. Cold boot reaches a usable local session and physical MIDI sequencing without a computer host or browser.
2. Each knob maps to its displayed contextual slot using shared parameter IDs; page/track changes avoid value jumps with the qualified control behavior.
3. Keyboard key-down/up, modifiers, repeats, layout and rollover have defined behavior; disconnect and input overload cannot leave held notes.
4. Create/edit/copy/paste/undo/transport/save and scale-locked QWERTY entry work with explicit note/edit/text modes and distinguish base edits, row locks and temporary overrides.
5. The display identifies selected and playing positions, mode, transport and eight labels/values/units; refresh/input bursts remain within the qualified processing budget.
6. Shared input traces pass in a host simulator and every physical control is validated on reference hardware.

## Out of scope

- An XOX button grid, mandatory touchscreen or eight-track limit inferred from eight knobs.

## Open questions

- Choose display rendering strategy and confirm control acceleration/pickup using the reference profile.
- Proposed for review; planning authorization is not acceptance of this decision.

## References

- [0032](0032-control-tracks-through-contextual-parameter-pages.md)
- [0033](0033-lock-qwerty-note-entry-to-musical-scales.md)
- [0038](0038-share-composition-state-through-portable-engine-boundaries.md)
- [0039](0039-qualify-a-reference-hardware-profile-before-firmware-expansion.md)

## Revision History

| Date | Revision | Author | Change |
|------|----------|--------|--------|
| 2026-09-13 | r1 | Codex | Initial proposal from code/backlog assessment and maintainer input. |

## Approvals

| Role | Name | Date | Signature |
|------|------|------|-----------|
