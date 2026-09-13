# 0032 — Terminal and standalone readiness plan

Owning ADR: [0001](../../adr/0001-record-architecture-decisions.md).

GitHub roadmap: [#358](https://github.com/delaudio/trk/issues/358).

Detailed plan: [terminal and standalone readiness](../terminal-standalone-readiness.md).

## Scope

Assess the current code, verification evidence, open GitHub backlog, and local
`ttry` framework. Publish an ordered readiness roadmap and actionable issues
for a reliable terminal instrument and an ESP32 standalone instrument with
eight contextual knobs and a computer keyboard. Record missing decisions as
Proposed; hardware selection remains open. This item delivers planning only.

## Exit criteria

1. A dated assessment distinguishes observed implementation, tests, gaps, and
   unverified hardware assumptions, following owning ADR AC1–AC3.
2. Every existing open issue has an explicit disposition; new issues have
   bounded scope, dependencies, and observable acceptance criteria.
3. Internal work items trace to existing or newly Proposed decisions, with
   no fabricated approvals or implementation status.
4. Roadmap and issue links are checked; the user's eight-knob and keyboard
   requirements appear in hardware selection, interaction, and qualification.

## Dependencies

- None for assessment and issue authoring.
- Product implementation requires subsequent decision acceptance and its own PR.

## Status

- Claimed by: Codex, 2026-09-13, `plan/terminal-esp32-readiness`.
- Blockers: none for planning; board, display, knob electronics, and audio profile remain open.
- Stopped: 2026-09-13 — This run: assessment, roadmap and issue reconciliation prepared and checked. Overall: planning verified, local documents pending PR integration. Yet to do: integrate planning documents; accept proposed decisions before implementation and run the named release/hardware gates.
