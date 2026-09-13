---
adr: 0041
title: Play sample audio within a declared embedded budget
status: Proposed
date: 2026-09-13
owner: Codex
supersedes:
superseded-by:
depends-on: [0034, 0038, 0039]
tags: [esp32, audio, sampler]
---

# ADR 0041 — Play sample audio within a declared embedded budget

## Context

An autonomous sample instrument needs a physical audio path, but current CPAL integration and memory behavior cannot establish ESP32 capacity.

## Capability statement

The reference device plays a declared sampler/DSP subset through its own audio output using bounded resources and explicit unsupported-feature handling.

## User stories / scenarios

- As a musician, I want the capability above to behave predictably during a
  complete composition session, so I can rely on the instrument.
- As a maintainer, I want reproducible failure and success evidence, so platform
  limits and unfinished behavior are visible before release.

## Acceptance criteria

1. A licensed fixture plays audibly without external synth/computer within accepted sample-rate, channel, voice, sample and effect limits.
2. Voice allocation/stealing and note releases are deterministic with bounded click suppression; DSP state survives DMA block boundaries.
3. The audio path performs no unbounded allocation, storage I/O or input processing; measured heap/stack/CPU headroom remains within the reference profile under concurrent UI and input.
4. Captured physical output is compared against shared deterministic fixtures with documented numerical/acoustic tolerances and underrun recovery.
5. Unsupported or excessive project resources are rejected or explicitly converted before activation; sound is never silently omitted.

## Out of scope

- Full desktop DSP parity, audio recording input, SFZ layers and live internal resampling.

## Open questions

- Onboard audio is proposed v1 scope, not yet hardware-qualified; choose codec and supported engine limits in the reference profile.
- Proposed for review; planning authorization is not acceptance of this decision.

## References

- [0034](0034-preserve-bounded-continuous-realtime-processing.md)
- [0038](0038-share-composition-state-through-portable-engine-boundaries.md)
- [0039](0039-qualify-a-reference-hardware-profile-before-firmware-expansion.md)

## Revision History

| Date | Revision | Author | Change |
|------|----------|--------|--------|
| 2026-09-13 | r1 | Codex | Initial proposal from code/backlog assessment and maintainer input. |

## Approvals

| Role | Name | Date | Signature |
|------|------|------|-----------|
