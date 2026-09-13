# 0046 — Qualify and package a complete terminal release

Owning ADR(s): [0043](../../adr/0043-qualify-releases-against-complete-instrument-journeys.md).

GitHub issue: [#366](https://github.com/delaudio/trk/issues/366).

Priority: P1. Phase: Terminal readiness.

## Scope

CI currently runs the Rust job only on Ubuntu; passing unit tests does not establish installation, terminal recovery, devices or complete composition journeys.

Publish a repeatable terminal acceptance matrix and candidate packages, exercising clean installations and real device sessions.

Out of scope: Waiting for hardware firmware completion or every enhancement in the backlog.

## Exit criteria

Trace: 0043 AC1–AC3, AC6.

1. Full repository gate and ttry journeys pass on macOS/Linux with pinned fixtures; support terminal sizes, tmux and color fallback explicitly.
2. A clean install can create a sample-backed song, edit while playing, mix, save/reopen and export audio/MIDI using supplied licensed fixtures.
3. Test normal quit, panic and external SIGINT terminal restoration, device absence/disconnect, provider timeout and missing sample recovery.
4. Record at least a two-hour mixed editing/playback soak on named systems with zero crashes, data loss or stuck notes; publish xruns/latency rather than hiding them.
5. Validate release archives/Homebrew paths, upgrade/rollback instructions and accurate docs; no unresolved release-blocking P0/P1 defect is waived implicitly.

## Dependencies

- [dsp](0033-dsp.md) (#354).
- [save](0034-save.md) (#355).
- [ai](0035-ai.md) (#356).
- [ttry](0037-ttry.md) (#360).
- [ux](0038-ux.md) (#361).
- [follow](0039-follow.md) (#325).
- [cli](0040-cli.md) (#362).
- [runtime](0041-runtime.md) (#363).
- [recovery](0042-recovery.md) (#364).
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
