# 0049 — Add bounded onboard sample playback through I2S

Owning ADR(s): [0041](../../adr/0041-play-sample-audio-within-a-declared-embedded-budget.md).

GitHub issue: [#369](https://github.com/delaudio/trk/issues/369).

Priority: P1. Phase: Standalone prototype.

## Scope

The user wants a standalone instrument; onboard sample audio is the proposed v1 scope but the achievable voice/DSP budget is unmeasured.

Implement the qualified I2S/codec path and a declared subset of the shared sampler/DSP engine, with preallocated voices, sample buffers and control queues.

Out of scope: Full desktop DSP parity, polyphonic SFZ library, recording/resampling input or promised track counts before measurements.

## Exit criteria

Trace: 0041 AC1–AC5.

1. Play a licensed sample-backed project without an external synth or computer; sample rate, channel count, voices and supported effects match the accepted hardware profile.
2. Define deterministic voice stealing/note-off behavior and ramping; preserve DSP state across DMA blocks.
3. No SD reads, allocation, unbounded commands or logging in audio callbacks/interrupts; prove heap/stack/CPU headroom with all eight knobs, keyboard and display active.
4. Compare recorded device output and shared offline fixtures with documented tolerances; test underrun recovery, stop/mute and clipping.
5. Reject or explicitly pre-render unsupported assets/effects before activation; do not silently omit sound.

## Dependencies

- [hardware](0036-hardware.md) (#359).
- [portable](0044-portable.md) (#365).
- [runtime](0041-runtime.md) (#363).
- [firmware](0047-firmware.md) (#367).
- Accept the owning Proposed decision(s) before implementation; an existing
  Implemented decision authorizes corrective work only within its current scope.
- Integration is a squash PR merged to main with CI green; do not advance a
  shared owning decision until all of its acceptance criteria are delivered.

## Status

- Claimed by:
- Blockers: decision acceptance and dependencies above; hardware evidence where applicable.
- Stopped:
