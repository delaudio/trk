---
adr: 0035
title: Preserve recoverable project writes
status: Proposed
date: 2026-09-13
owner: Codex
supersedes:
superseded-by:
depends-on: [0025, 0027]
tags: [persistence, recovery]
---

# ADR 0035 — Preserve recoverable project writes

## Context

The current predictable temporary path can destroy unrelated files. Project usability also requires dirty-state protection and recovery from interrupted work.

## Capability statement

Project writes and recovery preserve the last complete project and provide explicit recovery choices after failure or interruption.

## User stories / scenarios

- As a musician, I want the capability above to behave predictably during a
  complete composition session, so I can rely on the instrument.
- As a maintainer, I want reproducible failure and success evidence, so platform
  limits and unfinished behavior are visible before release.

## Acceptance criteria

1. Host saves exclusively create owned temporary files and replace the destination without truncating unrelated files or following pre-existing temporary entries.
2. Concurrent writes and injected serialization/write/sync/replace failures leave complete valid projects and clean up only owned resources.
3. Dirty open/quit/replace supports save/discard/cancel; unsuccessful saves keep unsaved data accessible.
4. Bounded recovery snapshots permit explicit recovery after process termination without overwriting the original.
5. Missing/corrupt samples and partial reloads produce actionable diagnostics without activating inconsistent song/sample state.

## Out of scope

- Device-filesystem power-loss guarantees, which belong to the transfer/storage decision.

## Open questions

- Choose recovery interval and retention limits before acceptance.
- Proposed for review; planning authorization is not acceptance of this decision.

## References

- [0025](0025-browse-and-restore-persistent-pattern-variations.md)
- [0027](0027-edit-and-hot-reload-projects-externally.md)

## Revision History

| Date | Revision | Author | Change |
|------|----------|--------|--------|
| 2026-09-13 | r1 | Codex | Initial proposal from code/backlog assessment and maintainer input. |

## Approvals

| Role | Name | Date | Signature |
|------|------|------|-----------|
