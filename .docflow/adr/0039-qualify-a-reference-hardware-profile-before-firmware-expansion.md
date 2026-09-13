---
adr: 0039
title: Qualify a reference hardware profile before firmware expansion
status: Proposed
date: 2026-09-13
owner: Codex
supersedes:
superseded-by:
depends-on: []
tags: [esp32, hardware, qualification]
---

# ADR 0039 — Qualify a reference hardware profile before firmware expansion

## Context

The maintainer has specified eight default knobs and a computer keyboard, analogous to an Elektron-style instrument without an XOX grid. Board, display and knob electronics remain undecided.

## Capability statement

A measured reference ESP32 hardware profile establishes peripheral coexistence and resource budgets before product firmware promises are made.

## User stories / scenarios

- As a musician, I want the capability above to behave predictably during a
  complete composition session, so I can rely on the instrument.
- As a maintainer, I want reproducible failure and success evidence, so platform
  limits and unfinished behavior are visible before release.

## Acceptance criteria

1. Compare viable ESP32-family options and runtime stacks; record selected board, toolchain, BOM, pins, buses, power and debug/USB topology.
2. Demonstrate eight controls, display, keyboard host input, MIDI and an I2S probe concurrently; distinguish measured results from untested assumptions.
3. Resolve encoder/pot behavior, display dimensions, storage and independent power; proposed wired USB HID includes key releases, modifiers, rollover, disconnect and VBUS supply.
4. Publish numeric limits for memory, flash, stack, CPU, voices, tracks, samples, DSP, input/display latency, audio buffers and boot before dependent work begins.
5. Explicitly accept or revise the proposed onboard-audio v1 scope; MIDI-only bring-up is an intermediate proof.

## Out of scope

- Purchasing hardware, fixed track counts, custom PCB/enclosure and manufacturing certification.

## Open questions

- Board, budget, display, knob type, keyboard transport, audio/codec and power remain open; the eight controls and computer keyboard are fixed user requirements.
- Proposed for review; planning authorization is not acceptance of this decision.

## References

- [Espressif USB host and HID examples](https://docs.espressif.com/projects/esp-usb/en/latest/esp32s3/usb_host.html)
- [Espressif I2S guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/peripherals/i2s.html)
- [esp-idf-hal runtime options](https://github.com/esp-rs/esp-idf-hal)
- [esp-hal supported targets](https://github.com/esp-rs/esp-hal)

## Revision History

| Date | Revision | Author | Change |
|------|----------|--------|--------|
| 2026-09-13 | r1 | Codex | Initial proposal from code/backlog assessment and maintainer input. |

## Approvals

| Role | Name | Date | Signature |
|------|------|------|-----------|
