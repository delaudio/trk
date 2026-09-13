# 0042 — Recover unsaved work and make sample relinking predictable

Owning ADR(s): [0035](../../adr/0035-preserve-recoverable-project-writes.md).

GitHub issue: [#364](https://github.com/delaudio/trk/issues/364).

Priority: P1. Phase: Terminal readiness.

## Scope

Atomic explicit save alone does not cover interrupted sessions, missing samples and invalid reloads; these failures must be tested as user journeys.

Inventory existing dirty/confirm/reload safeguards first, then close recovery gaps with bounded recovery snapshots and actionable missing-asset handling.

Out of scope: A second project format or firmware FAT crash guarantees.

## Exit criteria

Trace: 0035 AC3–AC5.

1. Dirty quit/open/replace has save/discard/cancel behavior; failure leaves the editor and unsaved data accessible.
2. A killed-session test reopens a recoverable snapshot without overwriting the original project; recovery selection is explicit.
3. Missing/corrupt assets list affected tracks and allow relink; a partial reload never activates mismatched sample IDs.
4. Snapshot retention, max recovery work and disk-full/unwritable behavior are bounded and covered by filesystem fault tests and a ttry journey.

## Dependencies

- [save](0034-save.md) (#355).
- [ux](0038-ux.md) (#361).
- Accept the owning Proposed decision(s) before implementation; an existing
  Implemented decision authorizes corrective work only within its current scope.
- Integration is a squash PR merged to main with CI green; do not advance a
  shared owning decision until all of its acceptance criteria are delivered.

## Status

- Claimed by:
- Blockers: decision acceptance and dependencies above; hardware evidence where applicable.
- Stopped:
