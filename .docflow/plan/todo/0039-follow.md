# 0039 — Decouple playback position from editing and expose a follow toggle

Owning ADR(s): [0036](../../adr/0036-expose-coherent-keyboard-composition-workflows.md).

GitHub issue: [#325](https://github.com/delaudio/trk/issues/325).

Priority: P1. Phase: Terminal readiness.

## Scope

Issue #325 asks for free editing during playback, but the proposed F shortcut must be reconciled with existing parameter-page controls.

Separate playback cursor, edit cursor and viewport; expose one typed follow action through command/palette and a conflict-checked scoped binding.

Out of scope: A globally reserved F key or terminal sub-cell smooth animation.

## Exit criteria

Trace: 0036 AC3–AC4, AC6.

1. Editing another row/pattern during playback does not jump the cursor or restart transport.
2. Follow on/off preserves selection and returns predictably to the active playing pattern when requested.
3. Playing and editing locations remain distinguishable, including off-screen playback; no arbitrary animation requirement on slow terminals.
4. Test 140+ BPM with keyboard/mouse edits, pattern changes, overlays, resize and undo; verify runtime event continuity plus PTY state.

## Dependencies

- [ux](0038-ux.md) (#361).
- Accept the owning Proposed decision(s) before implementation; an existing
  Implemented decision authorizes corrective work only within its current scope.
- Integration is a squash PR merged to main with CI green; do not advance a
  shared owning decision until all of its acceptance criteria are delivered.

## Status

- Claimed by:
- Blockers: decision acceptance and dependencies above; hardware evidence where applicable.
- Stopped:
