# 0050 — Transfer portable project bundles between desktop and standalone storage

Owning ADR(s): [0042](../../adr/0042-exchange-validated-project-bundles-with-standalone-storage.md), [0035](../../adr/0035-preserve-recoverable-project-writes.md).

GitHub issue: [#370](https://github.com/delaudio/trk/issues/370).

Priority: P1. Phase: Standalone prototype.

## Scope

Desktop project JSON references samples and history, but there is no bounded device profile validation, asset bundling or removable-storage recovery contract.

Add deterministic project-plus-assets packaging and target validation, plus device load/save that preserves desktop semantics and protects against interrupted writes.

Out of scope: Assuming FAT rename is equivalent to host POSIX atomic replacement; mandatory Wi-Fi transfer.

## Exit criteria

Trace: 0042 AC1–AC5; 0035 AC1–AC2 as host boundary only.

1. Bundle relative asset paths, checksums and format/profile versions; load the same fixture on desktop and hardware without original absolute paths.
2. Validate RAM/sample/voice/DSP limits before activation, including missing/corrupt assets and over-budget projects; report every unsupported feature with a concrete remedy.
3. Device edit/save/reopen on desktop preserves supported notes, timing, locks and metadata; unknown host-only fields are retained or original is preserved with explicit refusal.
4. Use an A/B or journaled strategy appropriate to the selected filesystem; power-cut tests at each write stage recover the last complete project.
5. Storage reads are buffered outside realtime work; removal/full/corrupt card cannot hang playback or silently destroy the last valid save.

## Dependencies

- [hardware](0036-hardware.md) (#359).
- [portable](0044-portable.md) (#365).
- [save](0034-save.md) (#355).
- [embedded_audio](0049-embedded-audio.md) (#369).
- Accept the owning Proposed decision(s) before implementation; an existing
  Implemented decision authorizes corrective work only within its current scope.
- Integration is a squash PR merged to main with CI green; do not advance a
  shared owning decision until all of its acceptance criteria are delivered.

## Status

- Claimed by:
- Blockers: decision acceptance and dependencies above; hardware evidence where applicable.
- Stopped:
