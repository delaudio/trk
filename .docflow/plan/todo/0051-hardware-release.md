# 0051 — Qualify standalone performance, recovery and firmware delivery on real hardware

Owning ADR(s): [0043](../../adr/0043-qualify-releases-against-complete-instrument-journeys.md).

GitHub issue: [#371](https://github.com/delaudio/trk/issues/371).

Priority: P1. Phase: Standalone release.

## Scope

Host tests and cross-compilation cannot validate USB HID, DMA, SD power interruption, knob electronics or physical timing.

Build a reproducible hardware-in-the-loop acceptance suite, release image and recovery procedure for the selected reference hardware.

Out of scope: Treating a simulator or ttry pass as physical qualification; mass-production certification.

## Exit criteria

Trace: 0043 AC3–AC5.

1. Publish BOM/revision, pin map, power/USB topology, display, keyboard compatibility list and firmware/toolchain identities.
2. Replay deterministic songs and keyboard/knob sequences; capture MIDI timestamps, audio, xruns, memory high-water, boot and input-to-sound latency against budgets fixed during qualification.
3. Run a two-hour maximum-supported-load soak with display, all eight knobs, keyboard and storage activity: zero crashes, stuck notes, lost input releases or unexplained underruns.
4. Inject keyboard/MIDI/SD disconnects, power interruption during save and bad firmware/update attempts; verify last-valid-project and documented recovery.
5. Flash/upgrade/recover from a clean setup without requiring a browser companion or development checkout at normal runtime.
6. Complete a standalone create → play → live edit → save → reboot → reopen → desktop roundtrip journey and record maintainer acceptance.

## Dependencies

- [controls](0048-controls.md) (#368).
- [embedded_audio](0049-embedded-audio.md) (#369).
- [transfer](0050-transfer.md) (#370).
- [sync](0045-sync.md) (#330).
- Accept the owning Proposed decision(s) before implementation; an existing
  Implemented decision authorizes corrective work only within its current scope.
- Integration is a squash PR merged to main with CI green; do not advance a
  shared owning decision until all of its acceptance criteria are delivered.

## Status

- Claimed by:
- Blockers: decision acceptance and dependencies above; hardware evidence where applicable.
- Stopped:
