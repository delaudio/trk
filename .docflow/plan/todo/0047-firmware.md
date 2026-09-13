# 0047 — Bring up standalone firmware with keyboard input and MIDI sequencing

Owning ADR(s): [0040](../../adr/0040-operate-standalone-through-eight-knobs-and-a-computer-keyboard.md), [0038](../../adr/0038-share-composition-state-through-portable-engine-boundaries.md).

GitHub issue: [#367](https://github.com/delaudio/trk/issues/367).

Priority: P1. Phase: Standalone prototype.

## Scope

There is no ESP32 firmware entry point or board backend in the workspace.

Add the selected firmware target, boot path, input adapters and physical MIDI backend; use the shared scheduler and a fixture song as the first complete hardware slice.

Out of scope: A serial-terminal frontend requiring a laptop, browser UI or an XOX button grid.

## Exit criteria

Trace: 0040 AC1, AC3, AC6; 0038 AC1–AC2, AC5.

1. Build/flash from a clean checkout with documented pinned tools and a serial diagnostic channel independent of the keyboard host port.
2. Cold boot without a computer host; enumerate a connected keyboard and sequence the fixture to physical MIDI.
3. Support press/release/modifiers, repeat suppression for live notes, layout mapping, keyboard rollover and disconnect note cleanup.
4. Test start/stop/continue/panic, clock input/output and MIDI reconnect; interrupt handlers do no unbounded musical work.
5. Collect firmware size, RAM/stack high-water and scheduling traces within the qualified budget.

## Dependencies

- [hardware](0036-hardware.md) (#359).
- [portable](0044-portable.md) (#365).
- [sync](0045-sync.md) (#330).
- Accept the owning Proposed decision(s) before implementation; an existing
  Implemented decision authorizes corrective work only within its current scope.
- Integration is a squash PR merged to main with CI green; do not advance a
  shared owning decision until all of its acceptance criteria are delivered.

## Status

- Claimed by:
- Blockers: decision acceptance and dependencies above; hardware evidence where applicable.
- Stopped:
