# 0044 — Extract a portable composition session and isolate host adapters

Owning ADR(s): [0038](../../adr/0038-share-composition-state-through-portable-engine-boundaries.md).

GitHub issue: [#365](https://github.com/delaudio/trk/issues/365).

Priority: P1. Phase: Shared engine.

## Scope

Core is a useful leaf, but app orchestration, Instant/channels, history, host paths and CPAL/midir are coupled to desktop startup; current features cannot select a firmware build.

Separate typed musical actions/snapshots, sequencing and bounded processing from terminal/filesystem/device adapters. Share the session boundary with #357 without making web expansion a dependency.

Out of scope: Porting desktop TUI/AI/web wholesale to the MCU or building a general plugin runtime.

## Exit criteria

Trace: 0038 AC1–AC5.

1. A deterministic headless harness applies edit/transport/parameter actions and produces the same project state and event trace as desktop fixtures.
2. Firmware dependency checks exclude CPAL, midir host backends, Crossterm, Ratatui, subprocess AI, HTTP companion and desktop import tooling from the firmware graph.
3. Provide narrow clock, MIDI, audio buffer, storage and input interfaces; platform code owns wall-clock reads, threads/tasks and filesystem effects.
4. Keep schema compatibility, stable IDs, undo semantics and parameter descriptors; do not fork a second song model.
5. Host CI verifies adapter isolation and deterministic portable behavior without waiting for board selection. The firmware issue adds selected-target cross-compilation after hardware qualification; std/no_std is chosen there from evidence, not by blanket workspace conversion.

## Dependencies

- [decompose](0043-decompose.md) (#329).
- [runtime](0041-runtime.md) (#363).
- Accept the owning Proposed decision(s) before implementation; an existing
  Implemented decision authorizes corrective work only within its current scope.
- Integration is a squash PR merged to main with CI green; do not advance a
  shared owning decision until all of its acceptance criteria are delivered.

## Status

- Claimed by:
- Blockers: decision acceptance and dependencies above; hardware evidence where applicable.
- Stopped:
