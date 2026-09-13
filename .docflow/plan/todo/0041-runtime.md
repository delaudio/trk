# 0041 — Bound realtime work and surface audio/MIDI device failures

Owning ADR(s): [0034](../../adr/0034-preserve-bounded-continuous-realtime-processing.md).

GitHub issue: [#363](https://github.com/delaudio/trk/issues/363).

Priority: P0. Phase: Terminal readiness.

## Scope

render_into allocates send buffers, the CPAL callback can resize scratch and drains commands without a batch bound; the stream error callback discards errors.

Prepare reusable buffers and graph state outside realtime work; bound queues and command application; report device faults through a nonblocking status path.

Out of scope: Promising universal jitter or latency independent of device and load.

## Exit criteria

Trace: 0034 AC2–AC5.

1. Instrument allocation and callback duration under the declared maximum graph/load; the steady-state callback allocates no memory, blocks on no locks and performs no file/network I/O.
2. Queue capacity, per-block command budget, coalescing and overflow behavior are explicit; stop/panic is never starved by parameter floods.
3. Disconnect, stream failure and unsupported device configuration are visible; retry/reselect and stop do not freeze the UI or leave stuck notes.
4. Stress playback while editing, loading assets and flooding knobs; record buffer size, latency, xruns and recovery outcomes.
5. Offline export and realtime use consistent routing/voice semantics without forcing desktop device dependencies into the portable engine.

## Dependencies

- [dsp](0033-dsp.md) (#354).
- Accept the owning Proposed decision(s) before implementation; an existing
  Implemented decision authorizes corrective work only within its current scope.
- Integration is a squash PR merged to main with CI green; do not advance a
  shared owning decision until all of its acceptance criteria are delivered.

## Status

- Claimed by:
- Blockers: decision acceptance and dependencies above; hardware evidence where applicable.
- Stopped:
