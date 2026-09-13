# 0043 — Finish focused TUI/core decomposition before extracting the portable engine

Owning ADR(s): [0038](../../adr/0038-share-composition-state-through-portable-engine-boundaries.md).

GitHub issue: [#329](https://github.com/delaudio/trk/issues/329).

Priority: P1. Phase: Shared engine.

## Scope

Current measured sizes are 3,610 lines in render.rs and 2,969 in model.rs; previous issue counts and architecture-roadmap numbers are stale.

Move cohesive model/render modules incrementally, preserving serialization and behavior; avoid expanding the baselined files during later feature work.

Out of scope: Rewriting working domains or requiring all workspace soft warnings to disappear.

## Exit criteria

Trace: 0038 AC4.

1. Remove the two current baseline exceptions while respecting the repository per-domain hard limits.
2. Pattern/cell/track/song and render ownership is explicit; JSON decoding and host persistence do not move into the pure model.
3. Fixtures, public reexports, deterministic traces and snapshots retain behavior; each extraction is independently reviewable.
4. Refresh the historical architecture roadmap with measured completion evidence and links.

## Dependencies

- [ttry](0037-ttry.md) (#360).
- Accept the owning Proposed decision(s) before implementation; an existing
  Implemented decision authorizes corrective work only within its current scope.
- Integration is a squash PR merged to main with CI green; do not advance a
  shared owning decision until all of its acceptance criteria are delivered.

## Status

- Claimed by:
- Blockers: decision acceptance and dependencies above; hardware evidence where applicable.
- Stopped:
