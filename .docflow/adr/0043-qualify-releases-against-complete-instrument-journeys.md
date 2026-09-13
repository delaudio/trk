---
adr: 0043
title: Qualify releases against complete instrument journeys
status: Proposed
date: 2026-09-13
owner: Codex
supersedes:
superseded-by:
depends-on: [0034, 0035, 0036, 0037]
tags: [release, testing, reliability]
---

# ADR 0043 — Qualify releases against complete instrument journeys

## Context

The existing Ubuntu Rust CI gate is valuable but does not demonstrate packaged installs, real devices, physical timing or recoverability.

## Capability statement

Terminal and standalone releases carry reproducible evidence for complete composition journeys and declared operating limits, with independent release gates.

## User stories / scenarios

- As a musician, I want the capability above to behave predictably during a
  complete composition session, so I can rely on the instrument.
- As a maintainer, I want reproducible failure and success evidence, so platform
  limits and unfinished behavior are visible before release.

## Acceptance criteria

1. Terminal candidates pass the full repository gate, pinned PTY journeys and clean-install/upgrade checks on supported macOS/Linux environments.
2. Normal exit, panic, external signals, device loss, invalid assets and save failures have recorded recovery evidence.
3. Terminal and hardware each complete at least a two-hour supported-load soak without crashes, lost saves or stuck notes, publishing latency/xruns and the precise configuration.
4. Standalone releases additionally identify BOM/firmware/toolchain, physical MIDI/audio and input measurements, all eight knobs, USB keyboard, storage power-cut and firmware recovery outcomes.
5. A device create/play/edit/save/reboot/reopen/desktop-transfer journey passes; unresolved release blockers prevent a ready claim.
6. Terminal release does not wait for device manufacture or optional AI/web/interop features.

## Out of scope

- Mass production certification or treating host simulation as hardware proof.

## Open questions

- Ratify the final operating budgets and acceptance fixture with the maintainer before release qualification.
- Proposed for review; planning authorization is not acceptance of this decision.

## References

- [0034](0034-preserve-bounded-continuous-realtime-processing.md)
- [0035](0035-preserve-recoverable-project-writes.md)
- [0036](0036-expose-coherent-keyboard-composition-workflows.md)
- [0037](0037-verify-user-journeys-through-a-real-terminal.md)

## Revision History

| Date | Revision | Author | Change |
|------|----------|--------|--------|
| 2026-09-13 | r1 | Codex | Initial proposal from code/backlog assessment and maintainer input. |

## Approvals

| Role | Name | Date | Signature |
|------|------|------|-----------|
