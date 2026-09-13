# 0036 — Qualify an ESP32 platform for eight knobs and a computer keyboard

Owning ADR(s): [0039](../../adr/0039-qualify-a-reference-hardware-profile-before-firmware-expansion.md).

GitHub issue: [#359](https://github.com/delaudio/trk/issues/359).

Priority: P0. Phase: Hardware qualification.

## Scope

No firmware target exists. The required instrument has eight contextual knobs plus a computer keyboard; board, display and controls are not selected.

Run a bounded feasibility prototype before committing a board/BOM. Compare an ESP32-S3 candidate with other viable ESP32-family options. Evaluate ESP-IDF/std versus a smaller no_std runtime using actual peripheral support.

Out of scope: Custom PCB, enclosure manufacturing, battery certification, assumed full desktop DSP parity.

## Exit criteria

Trace: 0039 AC1–AC5.

1. Record a board/toolchain decision with BOM, pin map, USB topology and power budget; no purchase is implied by this issue.
2. Demonstrate keyboard input, all eight knobs, display refresh, MIDI and an I2S audio probe concurrently on the candidate; list missing hardware evidence explicitly.
3. For the proposed wired USB keyboard baseline, prove USB HOST/HID enumeration, key-down/up, modifiers, disconnect/reconnect, VBUS supply and flashing/debug coexistence. A USB device connector alone does not satisfy this.
4. Resolve encoder versus potentiometer, push switches, debounce/acceleration versus pickup, display size, storage interface and independent power.
5. Measure internal RAM/PSRAM/flash, CPU, DMA buffers and bus contention; publish numeric budgets for tracks, voices, sample rate, sample pool, DSP, UI/input latency and boot time before dependent implementation.
6. Decide whether onboard sample audio is in v1; the proposed roadmap includes it. A MIDI-only prototype is an intermediate gate, not silently the finished instrument.

## Dependencies

- No prerequisite implementation item.
- Accept the owning Proposed decision(s) before implementation; an existing
  Implemented decision authorizes corrective work only within its current scope.
- Integration is a squash PR merged to main with CI green; do not advance a
  shared owning decision until all of its acceptance criteria are delivered.

## Status

- Claimed by:
- Blockers: decision acceptance and dependencies above; hardware evidence where applicable.
- Stopped:
