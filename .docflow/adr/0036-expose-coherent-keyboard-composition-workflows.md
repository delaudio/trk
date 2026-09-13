---
adr: 0036
title: Expose coherent keyboard composition workflows
status: Proposed
date: 2026-09-13
owner: Codex
supersedes:
superseded-by:
depends-on: [0018, 0019, 0020, 0032, 0033]
tags: [ux, keyboard, cli]
---

# ADR 0036 — Expose coherent keyboard composition workflows

## Context

Existing parameter pages and note entry coexist with many modes, static demo labels, permissive CLI parsing and overlapping proposed single-letter shortcuts.

## Capability statement

The essential composition loop is discoverable through truthful views and mode-aware actions, with editing independent of playback and predictable script behavior.

## User stories / scenarios

- As a musician, I want the capability above to behave predictably during a
  complete composition session, so I can rely on the instrument.
- As a maintainer, I want reproducible failure and success evidence, so platform
  limits and unfinished behavior are visible before release.

## Acceptance criteria

1. Create/open, select sample or MIDI output, enter notes, play, edit, mix, save and reopen can be completed with the keyboard using shipped help and licensed fixtures.
2. Displayed paths, format, parameter values and telemetry derive from current state or explicitly show unavailable; no demo-only values masquerade as live data.
3. An explicit mode/action matrix prevents conflicts among text entry, QWERTY notes, modifiers, overlays, transport and eight parameter slots.
4. Edit cursor, playing cursor and viewport are separate; follow can be toggled without disrupting playback or losing selection.
5. Invalid CLI options, values and extra arguments fail before side effects, with nonzero exit and stderr diagnostics; valid scripted output remains clean.
6. Core flows are verified at 80x24, 120x40 and 160x48 and with color fallback; maintainer walkthrough findings are recorded.

## Out of scope

- Every advanced editor or globally reserving the letters proposed in older issues.

## Open questions

- Finalize action bindings and the minimal first-session sound fixture before acceptance.
- Proposed for review; planning authorization is not acceptance of this decision.

## References

- [0018](0018-distinguish-unavailable-workspace-affordances.md)
- [0019](0019-compose-the-transport-header-by-width.md)
- [0020](0020-compose-contextual-status-hints-by-width.md)
- [0032](0032-control-tracks-through-contextual-parameter-pages.md)
- [0033](0033-lock-qwerty-note-entry-to-musical-scales.md)

## Revision History

| Date | Revision | Author | Change |
|------|----------|--------|--------|
| 2026-09-13 | r1 | Codex | Initial proposal from code/backlog assessment and maintainer input. |

## Approvals

| Role | Name | Date | Signature |
|------|------|------|-----------|
