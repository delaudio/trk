---
adr: 0034
title: Preserve bounded continuous realtime processing
status: Proposed
date: 2026-09-13
owner: Codex
supersedes:
superseded-by:
depends-on: [0026]
tags: [audio, realtime]
---

# ADR 0034 — Preserve bounded continuous realtime processing

## Context

Block-local DSP construction, callback buffer growth and discarded device errors prevent reliable live use. Existing calibration is a foundation, not evidence that the whole callback is bounded.

## Capability statement

Musical processing preserves state across blocks and performs bounded work, with explicit transport/graph reset and device-failure behavior.

## User stories / scenarios

- As a musician, I want the capability above to behave predictably during a
  complete composition session, so I can rely on the instrument.
- As a maintainer, I want reproducible failure and success evidence, so platform
  limits and unfinished behavior are visible before release.

## Acceptance criteria

1. Rendering identical input in different block partitions preserves track/send/master output within a stated numerical tolerance.
2. Steady-state realtime processing performs no allocation, blocking lock, filesystem or network operation; queue capacity and per-cycle work are bounded.
3. Control floods cannot starve stop, panic or note release; graph changes define state reuse and reset semantics.
4. Device failures reach the UI without blocking processing and support deterministic stop/retry behavior.
5. Offline/shared realtime fixtures cover delay/filter/modulation tails, multiple voices and graph changes; timing/load measurements identify the test configuration.

## Out of scope

- New effects and exact universal latency guarantees.

## Open questions

- Set per-profile timing/load limits before acceptance.
- Proposed for review; planning authorization is not acceptance of this decision.

## References

- [0026](0026-calibrate-realtime-output-with-live-metering.md)

## Revision History

| Date | Revision | Author | Change |
|------|----------|--------|--------|
| 2026-09-13 | r1 | Codex | Initial proposal from code/backlog assessment and maintainer input. |

## Approvals

| Role | Name | Date | Signature |
|------|------|------|-----------|
