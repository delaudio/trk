---
adr: 0038
title: Share composition state through portable engine boundaries
status: Proposed
date: 2026-09-13
owner: Codex
supersedes:
superseded-by:
depends-on: [0028, 0030, 0032]
tags: [architecture, embedded, session]
---

# ADR 0038 — Share composition state through portable engine boundaries

## Context

The song model is mostly separated, while scheduler, device, history and input orchestration remain host-bound. Browser work and firmware would otherwise extract competing cores.

## Capability statement

One composition model, typed action boundary and deterministic sequencing semantics serve host frontends and a constrained firmware profile through explicit platform adapters.

## User stories / scenarios

- As a musician, I want the capability above to behave predictably during a
  complete composition session, so I can rely on the instrument.
- As a maintainer, I want reproducible failure and success evidence, so platform
  limits and unfinished behavior are visible before release.

## Acceptance criteria

1. A headless harness replays shared actions to matching project state and MIDI/sample event traces.
2. Clock, device, storage and input effects are isolated; firmware dependency checks exclude desktop audio/MIDI/terminal and optional web/AI dependencies.
3. Stable IDs, project schema, validation, undo scope and parameter semantics remain consistent across adapters.
4. Incremental extraction preserves fixtures and public reexports and removes the two existing model/render file-size exceptions.
5. Host CI verifies adapter isolation and deterministic portable behavior independently of board selection. Selected-target cross-compilation and bounded runtime structures are completed by the firmware work after hardware qualification; std versus no_std follows peripheral and memory evidence.

## Out of scope

- Whole-workspace no_std conversion, a second song model or mandatory browser expansion.

## Open questions

- Select the minimum extracted crate/interface shape after the hardware experiment; avoid speculative general frameworks.
- Proposed for review; planning authorization is not acceptance of this decision.

## References

- [0028](0028-expose-a-local-web-companion.md)
- [0030](0030-edit-patterns-through-synchronized-piano-rolls.md)
- [0032](0032-control-tracks-through-contextual-parameter-pages.md)

## Revision History

| Date | Revision | Author | Change |
|------|----------|--------|--------|
| 2026-09-13 | r1 | Codex | Initial proposal from code/backlog assessment and maintainer input. |

## Approvals

| Role | Name | Date | Signature |
|------|------|------|-----------|
