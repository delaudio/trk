---
adr: 0037
title: Verify user journeys through a real terminal
status: Proposed
date: 2026-09-13
owner: Codex
supersedes:
superseded-by:
depends-on: [0022]
tags: [testing, tui, ttry]
---

# ADR 0037 — Verify user journeys through a real terminal

## Context

App and Ratatui tests do not execute the complete process/terminal boundary. The local ttry framework can launch trk, inject input and reconstruct screens, with documented VT limits.

## Capability statement

Real-terminal integration tests use a pinned ttry dependency to verify observable composition journeys and process cleanup on supported hosts.

## User stories / scenarios

- As a musician, I want the capability above to behave predictably during a
  complete composition session, so I can rely on the instrument.
- As a maintainer, I want reproducible failure and success evidence, so platform
  limits and unfinished behavior are visible before release.

## Acceptance criteria

1. CI launches the real binary on macOS and Linux using isolated config/assets and deterministic device adapters, without a sibling checkout or live provider credentials.
2. Journeys cover create/edit/undo/save/reopen, help/palette/focus, failure recovery, resize and unexpected exits.
3. Assertions wait on meaningful transitions and stable frames, not only a possibly stale header or fixed sleep.
4. Failures preserve command, input trace, dimensions, expected/actual text, process status and bounded cleanup diagnostics.
5. Pointer geometry, audio correctness, USB HID and hardware timing retain their separate tests; unsupported VT behavior receives a captured-trace parser fixture before reliance.

## Out of scope

- Replacing domain tests, full terminal emulation or adding ttry to firmware.

## Open questions

- Pin the ttry release or immutable revision selected for integration.
- Proposed for review; planning authorization is not acceptance of this decision.

## References

- [0022](0022-verify-pointer-dispatch-against-rendered-geometry.md)

## Revision History

| Date | Revision | Author | Change |
|------|----------|--------|--------|
| 2026-09-13 | r1 | Codex | Initial proposal from code/backlog assessment and maintainer input. |

## Approvals

| Role | Name | Date | Signature |
|------|------|------|-----------|
