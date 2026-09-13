---
adr: 0044
title: Synchronize sequencing to MIDI clock
status: Proposed
date: 2026-09-13
owner: Codex
supersedes:
superseded-by:
depends-on: [0038]
tags: [midi, timing, sync]
---

# ADR 0044 — Synchronize sequencing to MIDI clock

## Context

Input parsing and routing already support clock/transport messages, but incoming ticks do not currently drive scheduler tempo/phase. The older issue also mixes in Ableton Link.

## Capability statement

The shared sequencer supports internal timing and measured MIDI clock leader/follower operation with explicit source-loss and transport behavior.

## User stories / scenarios

- As a musician, I want the capability above to behave predictably during a
  complete composition session, so I can rely on the instrument.
- As a maintainer, I want reproducible failure and success evidence, so platform
  limits and unfinished behavior are visible before release.

## Acceptance criteria

1. Leader emits 24 PPQN with correct Start/Continue/Stop; follower derives tempo/phase and defines position/continue handling.
2. Source switch, timeout, reacquisition, jitter filtering and offset compensation are covered by deterministic fake-clock tests.
3. Stop, clock loss and disconnect cannot leave notes active or stall the UI.
4. Loopback and reference-hardware measurements meet ratified BPM/load/jitter/drift budgets before readiness claims.
5. Settings and status expose actual source/lock state while retaining existing routing controls.

## Out of scope

- Ableton Link and sample-accurate MIDI promises.

## Open questions

- Ratify tolerances, clock-loss fallback and continue/song-position semantics before acceptance.
- Proposed for review; planning authorization is not acceptance of this decision.

## References

- [0038](0038-share-composition-state-through-portable-engine-boundaries.md)

## Revision History

| Date | Revision | Author | Change |
|------|----------|--------|--------|
| 2026-09-13 | r1 | Codex | Initial proposal from code/backlog assessment and maintainer input. |

## Approvals

| Role | Name | Date | Signature |
|------|------|------|-----------|
