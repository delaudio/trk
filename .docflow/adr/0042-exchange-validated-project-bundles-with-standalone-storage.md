---
adr: 0042
title: Exchange validated project bundles with standalone storage
status: Proposed
date: 2026-09-13
owner: Codex
supersedes:
superseded-by:
depends-on: [0035, 0038, 0039, 0041]
tags: [projects, assets, storage]
---

# ADR 0042 — Exchange validated project bundles with standalone storage

## Context

Canonical project JSON is already portable in intent, but host paths, sample sizes, optional features and removable-storage failure semantics differ on the device.

## Capability statement

Projects and assets transfer as validated versioned bundles, preserving supported musical state and the last complete device save across storage failures.

## User stories / scenarios

- As a musician, I want the capability above to behave predictably during a
  complete composition session, so I can rely on the instrument.
- As a maintainer, I want reproducible failure and success evidence, so platform
  limits and unfinished behavior are visible before release.

## Acceptance criteria

1. Deterministic bundles include relative assets, checksums and version/profile metadata and load independently of original host paths.
2. Preflight checks declared memory, sample, voice and DSP budgets and reports every missing, invalid or unsupported resource before activation.
3. Device edits round-trip to desktop with supported timing/locks/metadata intact; unsupported host fields are preserved or replacement is explicitly refused.
4. Power-cut tests at each save stage recover the last complete state through a strategy appropriate to the actual filesystem.
5. Storage operations remain outside realtime processing; missing/full/corrupt/removed media cause actionable bounded failure.

## Out of scope

- Mandatory wireless transfer or assuming POSIX rename durability on FAT.

## Open questions

- Select bundle container, storage filesystem and recovery scheme after the hardware profile.
- Proposed for review; planning authorization is not acceptance of this decision.

## References

- [0035](0035-preserve-recoverable-project-writes.md)
- [0038](0038-share-composition-state-through-portable-engine-boundaries.md)
- [0039](0039-qualify-a-reference-hardware-profile-before-firmware-expansion.md)
- [0041](0041-play-sample-audio-within-a-declared-embedded-budget.md)

## Revision History

| Date | Revision | Author | Change |
|------|----------|--------|--------|
| 2026-09-13 | r1 | Codex | Initial proposal from code/backlog assessment and maintainer input. |

## Approvals

| Role | Name | Date | Signature |
|------|------|------|-----------|
