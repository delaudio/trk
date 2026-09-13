# 0048 — Build the standalone screen and eight-knob keyboard workflow

Owning ADR(s): [0040](../../adr/0040-operate-standalone-through-eight-knobs-and-a-computer-keyboard.md).

GitHub issue: [#368](https://github.com/delaudio/trk/issues/368).

Priority: P1. Phase: Standalone prototype.

## Scope

Existing core parameter pages define six pages and eight positions, but application behavior/rendering remains tied to terminal modes.

Implement a display frontend and eight physical contextual controls using shared parameter IDs/actions, with the computer keyboard as the main note/editor surface.

Out of scope: An XOX sequencer grid, mandatory touchscreen, or assuming eight knobs means eight tracks.

## Exit criteria

Trace: 0040 AC2–AC6.

1. Show selected track/pattern, edit/playback location, transport, mode and all eight parameter labels/values/units at the selected resolution.
2. Each physical knob controls the corresponding contextual slot; selecting a track/page never accidentally jumps its value. Apply pickup for pots or relative deltas/acceleration for encoders as qualified.
3. Keyboard-only create/edit/copy/paste/undo/save and scale-locked QWERTY entry work; explicit note/edit/text modes prevent shortcut conflicts.
4. Separate base parameter edits, row locks and temporary performance overrides; changes survive save/reload as specified and undo restores exactly the intended scope.
5. Display refresh and rapid eight-knob updates do not starve MIDI/audio; overflows coalesce values while preserving key releases and panic.
6. Replay shared input traces in a host simulator, then verify disconnect/reconnect, modifier chords and every knob on hardware.

## Dependencies

- [firmware](0047-firmware.md) (#367).
- [ux](0038-ux.md) (#361).
- [follow](0039-follow.md) (#325).
- Accept the owning Proposed decision(s) before implementation; an existing
  Implemented decision authorizes corrective work only within its current scope.
- Integration is a squash PR merged to main with CI green; do not advance a
  shared owning decision until all of its acceptance criteria are delivered.

## Status

- Claimed by:
- Blockers: decision acceptance and dependencies above; hardware evidence where applicable.
- Stopped:
