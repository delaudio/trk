# Current Focus

This file is the live snapshot of any in-flight session. It is short on purpose
— the durable record lives in git, `_agent/WORKLOG.md`, and `plan/done/`. The
queued work lives in `plan/todo/`.

If status files and git disagree, git is authoritative; correct this file.

## Active state

- **Branch:** `plan/terminal-esp32-readiness`.
- **Active item:** `.docflow/plan/todo/0032-terminal-and-standalone-readiness-plan.md`.
- **Blockers:** none for planning. Hardware selection and new decision acceptance remain future gates.
- **Pending integration:** local planning branch; roadmap #358 and issues #359–#372 are published, all 15 prior open issues reconciled. No product implementation claimed.

## Last shipped

Issue #322 implementation PR #352 and closeout PR #353 are merged;
assessment baseline is `f8c3935` on `main`.

## Next item

Maintainer resumed assessment and planning on 2026-09-13. Goal: reliable
terminal use and an ESP32 standalone instrument with eight contextual knobs
and a computer keyboard. Implementation is not part of this planning session.

## Exit criteria

1. Record evidence, release gates, hardware unknowns, and the role of `ttry`.
2. Reconcile existing issues and publish missing work with dependency links.
3. Leave proposed decisions and implementation items pending for review.

## Planning handoff

Read [the roadmap](../plan/terminal-standalone-readiness.md), then the eligible
queue item and its owning decision. New decisions 0034–0044 remain Proposed.
The terminal release does not depend on the hardware experiment completing.
Baseline: 965 Rust tests, format, Clippy and dependency checks pass; file-size
gate retains 55 warnings and two baseline exceptions. Real-PTY smoke passes.
Hardware and complete composition journeys remain unverified.
