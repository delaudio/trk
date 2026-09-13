# Terminal and standalone readiness roadmap

Assessment date: 2026-09-13. Baseline: `f8c3935cd6f533db510968cd7182d58b9d702324`.
Local and remote `main` matched; the working tree was initially clean. This
is a planning deliverable, not evidence that the product is ready.

Public execution index: [#358](https://github.com/delaudio/trk/issues/358). Internal planning item:
[0032](todo/0032-terminal-and-standalone-readiness-plan.md).

## Product direction and assumptions

Confirmed by the maintainer: reliable terminal use plus an ESP32 standalone
instrument with **eight default knobs and a computer keyboard**, inspired by
Elektron-style contextual controls, using the keyboard in place of an XOX
sequencer grid. The instrument needs a local display and independent runtime;
a laptop running a terminal or browser is not the standalone outcome.

Eight controls does not determine track or voice count. Reuse the existing
SRC / FLTR / AMP / FX / LFO / ALG pages and stable eight-slot order. Define
base parameter editing, row parameter locks and temporary performance overrides
separately so the same knob does not silently change editing scope.

Open choices: board/chip, display, knobs as encoders or potentiometers, push
switches, storage, audio codec/input, MIDI connectors, power, cost and enclosure.
Wired USB HID keyboard and onboard sample audio are proposed v1 assumptions to
qualify. Keyboard Bluetooth/PS2 alternatives and MIDI-only v1 require explicit
scope revision. Audio recording, full desktop DSP parity, battery operation and
custom PCB production are not presumed requirements.

## What the audit established

| Area | Evidence at baseline | Readiness implication |
|---|---|---|
| Musical foundations | Validated song/model, persistence/history, MIDI and sampler events, native DSP and deterministic tests already exist. | Keep these and close observed gaps; no rewrite from scratch. |
| Control model | `crates/trk-core/src/parameter_pages.rs` has six pages and eight encoder key positions; descriptors and parameter-lock semantics exist. | Share actions/descriptors with physical controls. |
| Audio continuity | Existing #354 reproduction; `realtime_sampler.rs:490` creates a fresh frame processor. | Block partition invariance and persistent state are P0. |
| Realtime work | `realtime_sampler.rs:278` allocates send buffers; `cpal_backend.rs` drains commands without a bound, resizes scratch and discards stream errors. | Bound resources and make device failure observable before profiling MCU capacity. |
| Persistence | `persistence.rs` uses a predictable sibling temp path with `File::create`. | #355 is a data-preservation blocker, separate from longer-term recovery. |
| Background work | #356 documents pipe-reader joins after direct-child exit bypassing the deadline. | Fix process-tree/deadline completion with synthetic providers. |
| UX truthfulness | `render/renoise_workspace.rs` hardcodes `~/Music/DemoSong/` and `Renoise Song`; seen in a stable real-PTY startup capture. | Remove demo values and inactive chrome from the essential workflow. |
| CLI | `cli.rs` ignores some failed numeric parses/extra positionals and can interpret unknown options as project paths. | Fail before side effects; add actual process tests. |
| Synchronization | `docs/midi-input-sync.md` documents clock/transport parsing but no incoming-tick BPM/phase lock. | Finish missing scheduler behavior, do not rebuild parsing. |
| Portability | Mandatory CPAL/midir/Crossterm/Ratatui/app dependencies; scheduler uses `Instant`/host channels, history uses wall time; no firmware target. | Share deterministic musical behavior through platform adapters and a constrained profile. `std` alone does not prove a port is impossible. |
| Code organization | render.rs 3,610 lines; model.rs 2,969; other domains already split. | Update #329 and retire the two measured exceptions incrementally. |
| Test coverage | 965 tests in 15 suites pass; Ubuntu-only Rust CI; no trk PTY suite. | Add real process journeys and macOS CI, then physical qualification. |
| Historical docs | `docs/architecture-roadmap.md` and `docs/tracker-mini-parity.md` retain historical counts/host-only assumptions. | Reconcile during implementation; do not mistake old matrices for current completion evidence. |

Read 213 issue records, including all 15 open issues, and checked current open
PRs (none at assessment). This was a targeted source/behavior assessment, not a
line-by-line security audit, hardware benchmark, or complete music-session test.
The three existing regression reports were corroborated in source; their
individual reproductions were not rerun in this planning pass.

## Delivery strategy

1. Repair P0 audio/save/provider failures. In parallel as an execution lane,
   qualify candidate hardware and establish PTY journey coverage; this does not
   authorize multiple agents in the single-agent repository.
2. Finish the terminal composition loop, honest UI, follow/edit separation,
   script behavior and failure recovery.
3. Extract portable session/scheduling boundaries and complete MIDI timing.
   Host extraction and terminal acceptance must not wait for physical hardware.
4. Ship a qualified terminal candidate once its own gate passes.
5. On selected hardware, deliver MIDI/keyboard boot first, then display/eight
   knobs, onboard audio, and safe project transfer/storage.
6. Qualify the complete physical instrument and its firmware recovery path.

P0 = immediate reliability/feasibility/test foundation. P1 = required for its
named release gate. P2 = optional expansion. Queue numbers express preferred
order among eligible work. A blocked hardware experiment must be recorded and
must not prevent independent host work; dependencies below are the release
ordering constraint. No calendar promise is made before hardware feasibility
and the first completed journey give meaningful estimates.

## Ordered work and dependency graph

| Queue | Issue | Work | Phase | Depends on |
|---:|---|---|---|---|
| [0033](todo/0033-dsp.md) | [#354](https://github.com/delaudio/trk/issues/354) | Preserve DSP state across realtime audio blocks (P0) | Terminal readiness | None |
| [0034](todo/0034-save.md) | [#355](https://github.com/delaudio/trk/issues/355) | Use exclusive unique temporary files when saving projects (P0) | Terminal readiness | None |
| [0035](todo/0035-ai.md) | [#356](https://github.com/delaudio/trk/issues/356) | Keep external AI provider deadlines active until all I/O completes (P0) | Terminal readiness | None |
| [0036](todo/0036-hardware.md) | [#359](https://github.com/delaudio/trk/issues/359) | Qualify an ESP32 platform for eight knobs and a computer keyboard (P0) | Hardware qualification | None |
| [0037](todo/0037-ttry.md) | [#360](https://github.com/delaudio/trk/issues/360) | Add real-terminal journey tests with a pinned ttry harness (P0) | Terminal readiness | None |
| [0038](todo/0038-ux.md) | [#361](https://github.com/delaudio/trk/issues/361) | Make the core composition workflow discoverable and remove demo-only UI data (P1) | Terminal readiness | [#360](https://github.com/delaudio/trk/issues/360) |
| [0039](todo/0039-follow.md) | [#325](https://github.com/delaudio/trk/issues/325) | Decouple playback position from editing and expose a follow toggle (P1) | Terminal readiness | [#361](https://github.com/delaudio/trk/issues/361) |
| [0040](todo/0040-cli.md) | [#362](https://github.com/delaudio/trk/issues/362) | Reject invalid CLI arguments and provide reliable script exit codes (P1) | Terminal readiness | [#360](https://github.com/delaudio/trk/issues/360) |
| [0041](todo/0041-runtime.md) | [#363](https://github.com/delaudio/trk/issues/363) | Bound realtime work and surface audio/MIDI device failures (P0) | Terminal readiness | [#354](https://github.com/delaudio/trk/issues/354) |
| [0042](todo/0042-recovery.md) | [#364](https://github.com/delaudio/trk/issues/364) | Recover unsaved work and make sample relinking predictable (P1) | Terminal readiness | [#355](https://github.com/delaudio/trk/issues/355), [#361](https://github.com/delaudio/trk/issues/361) |
| [0043](todo/0043-decompose.md) | [#329](https://github.com/delaudio/trk/issues/329) | Finish focused TUI/core decomposition before extracting the portable engine (P1) | Shared engine | [#360](https://github.com/delaudio/trk/issues/360) |
| [0044](todo/0044-portable.md) | [#365](https://github.com/delaudio/trk/issues/365) | Extract a portable composition session and isolate host adapters (P1) | Shared engine | [#329](https://github.com/delaudio/trk/issues/329), [#363](https://github.com/delaudio/trk/issues/363) |
| [0045](todo/0045-sync.md) | [#330](https://github.com/delaudio/trk/issues/330) | Complete MIDI clock leader/follower synchronization with measurable timing (P1) | Shared engine | [#365](https://github.com/delaudio/trk/issues/365), [#363](https://github.com/delaudio/trk/issues/363) |
| [0046](todo/0046-terminal-release.md) | [#366](https://github.com/delaudio/trk/issues/366) | Qualify and package a complete terminal release (P1) | Terminal readiness | [#354](https://github.com/delaudio/trk/issues/354), [#355](https://github.com/delaudio/trk/issues/355), [#356](https://github.com/delaudio/trk/issues/356), [#360](https://github.com/delaudio/trk/issues/360), [#361](https://github.com/delaudio/trk/issues/361), [#325](https://github.com/delaudio/trk/issues/325), [#362](https://github.com/delaudio/trk/issues/362), [#363](https://github.com/delaudio/trk/issues/363), [#364](https://github.com/delaudio/trk/issues/364), [#365](https://github.com/delaudio/trk/issues/365), [#330](https://github.com/delaudio/trk/issues/330) |
| [0047](todo/0047-firmware.md) | [#367](https://github.com/delaudio/trk/issues/367) | Bring up standalone firmware with keyboard input and MIDI sequencing (P1) | Standalone prototype | [#359](https://github.com/delaudio/trk/issues/359), [#365](https://github.com/delaudio/trk/issues/365), [#330](https://github.com/delaudio/trk/issues/330) |
| [0048](todo/0048-controls.md) | [#368](https://github.com/delaudio/trk/issues/368) | Build the standalone screen and eight-knob keyboard workflow (P1) | Standalone prototype | [#367](https://github.com/delaudio/trk/issues/367), [#361](https://github.com/delaudio/trk/issues/361), [#325](https://github.com/delaudio/trk/issues/325) |
| [0049](todo/0049-embedded-audio.md) | [#369](https://github.com/delaudio/trk/issues/369) | Add bounded onboard sample playback through I2S (P1) | Standalone prototype | [#359](https://github.com/delaudio/trk/issues/359), [#365](https://github.com/delaudio/trk/issues/365), [#363](https://github.com/delaudio/trk/issues/363), [#367](https://github.com/delaudio/trk/issues/367) |
| [0050](todo/0050-transfer.md) | [#370](https://github.com/delaudio/trk/issues/370) | Transfer portable project bundles between desktop and standalone storage (P1) | Standalone prototype | [#359](https://github.com/delaudio/trk/issues/359), [#365](https://github.com/delaudio/trk/issues/365), [#355](https://github.com/delaudio/trk/issues/355), [#369](https://github.com/delaudio/trk/issues/369) |
| [0051](todo/0051-hardware-release.md) | [#371](https://github.com/delaudio/trk/issues/371) | Qualify standalone performance, recovery and firmware delivery on real hardware (P1) | Standalone release | [#368](https://github.com/delaudio/trk/issues/368), [#369](https://github.com/delaudio/trk/issues/369), [#370](https://github.com/delaudio/trk/issues/370), [#330](https://github.com/delaudio/trk/issues/330) |

The terminal critical path is **P0 repairs → PTY/UX and runtime bounds → focused
extraction → shared session → MIDI sync → terminal qualification**, with recovery
and CLI work joining the release gate. Hardware is a separate prerequisite for
**firmware MIDI/keyboard → local controls + audio → transfer → physical release**.
Do not move any implementation item to `done` on issue creation or a local test
pass. Completion remains a squash PR merged to `main` with CI green. Shared
owning decisions advance only when all their criteria are actually delivered.

## What happens to the old backlog

| Existing issue | Disposition |
|---|---|
| #354, #355, #356 | First P0 corrective work; retain original reproductions and add delivery criteria. |
| #325 | Required coherent live editing; scoped follow action instead of assuming global F. |
| #329 | Required incremental extraction; update file counts and ownership. |
| #330 | Finish actual MIDI clock leader/follower behavior; split host Ableton Link to [#372](https://github.com/delaudio/trk/issues/372). |
| #323 | Slicing after essential releases; boundary and undo semantics before hotkeys. |
| #324 | Ratchets/microtiming after shared timing; inventory existing FX first. |
| #326 | External MIDI Learn after essential releases; built-in knobs do not depend on it. |
| #327 | Full visual mixer later; basic audible mix/control and truthful meters remain essential. No eight-track restriction. |
| #328 | Optional ghost-note overlay, reusing current harmony/piano-roll foundations. |
| #331 | Separate later slices for bounded polyphony, resampling and velocity layers; no single combined implementation PR. |
| #332 | Optional host AI after #356 and shared edit/history semantics. |
| #333 | Classic format import later, one format/fixture boundary at a time. |
| #357 | Shared extraction belongs to [#365](https://github.com/delaudio/trk/issues/365); full web expansion follows essential gates. No browser dependency for firmware. |

No existing issue is closed as part of planning. Each receives explicit scope,
priority/dependency or deferral notes, preserving original intent. Optional work
is not silently promoted into the release gate merely because it is already open.

## How ttry fits

Inspected the local clean checkout at
`/Users/fdg/dev/current/ttry`, revision
`4eebc904083d3fe3b2950659e287d8990c42c0bb`, including README, session,
screen, input, runner and integration-test surfaces. A temporary Rust harness
used it as a path dependency, launching the built `trk` in a real PTY with an
empty isolated config and temporary working directory. It verified startup,
Help: Basics, Command Palette, return to Normal, resize from 120x40 to 80x24,
compact Help and bounded session cleanup. No playback or external device was
activated. This exploratory harness is not added as a production test dependency.

The first text captures exposed an assertion pitfall: `Help` also appears in
the persistent status hint, and a matching title can arrive before the rest of
the frame. Refined probes match modal-specific titles, wait for the mode change,
and use screen-version notifications for a bounded quiet interval before capture.
A stopped-screen quiet interval is suitable for this probe; future running
playback tests should assert semantic regions instead of expecting a whole
animated screen to become idle.

Pin ttry by version/immutable revision in the future CI integration; do not
commit a sibling path dependency. Its PTY model does not prove USB HID behavior,
real audio timing or rotary electronics. Current VT limitations include missing
mouse tracking, default text-only snapshots, partial private-mode and
synchronized-update support. Keep geometry/render tests for mouse correctness.
Only request upstream parser changes after a captured trk output/input trace
shows the exact missing behavior. No ttry code or issues were modified here.

## Layered verification and release gates

| Layer | Evidence required | What it does not prove |
|---|---|---|
| Model/actions | Deterministic state/event traces, undo, schema fixtures, bounds/property tests | Physical device timing |
| Persistence | Concurrent saves, injected I/O failures, dirty-state/recovery journeys | FAT power-cut behavior without board tests |
| Audio/scheduler | Fake-clock deadlines, DSP block partitions/tails, realtime/offline parity, allocation and callback budgets | Per-board performance without measurements |
| TUI/process | Ratatui geometry plus pinned ttry journeys and terminal restoration | Keyboard HID, knob electronics, acoustics |
| Embedded build/simulator | Dependency isolation, resource accounting and replayed actions/input | Bus contention, power or DMA correctness |
| Hardware-in-the-loop | MIDI timestamp capture, physical audio, all controls/keyboard, storage fault and power-cut matrix | Unqualified boards or loads |

**Terminal gate:** full local gate, dependency guard, macOS/Linux PTY matrix and
clean install; create/select sound/edit/play/live-edit/mix/save/reopen/export;
normal quit/panic/external SIGINT restoration; absent/disconnected device and
provider/save/asset failures; at least a two-hour named-system soak with zero
crashes, lost saves or stuck notes and published latency/xrun results.

**Standalone gate:** independent cold boot, selected display, eight controls,
computer keyboard, physical MIDI and ratified onboard audio profile; numeric
memory/CPU/stack/voice/sample/DSP/input/display/boot/timing limits fixed during
qualification; two-hour maximum-supported-load soak; unplug/replug and power-cut
recovery; create/play/edit/save/reboot/reopen/desktop roundtrip; reproducible
firmware image, update and recovery instructions. Firmware updater failure must
leave a documented way to boot/flash a known-good image.

The proposed two-hour soaks are planning acceptance targets, not measurements
already achieved. More ambitious live/production reliability targets can extend
them after baseline data. No unresolved release blocker is waived implicitly.

## Hardware decision boundary

ESP32-S3 is a candidate for the initial experiment, not a committed board. Its
USB host stack has class-driver/HID examples and the target supports an I2S/DMA
audio path. Those facts do not establish keyboard/codec/display/SD coexistence,
usable RAM or adequate processing headroom for trk. Confirm against pinned SDK
and board revisions during qualification.

The proposed wired keyboard connection needs **USB host** mode and suitable
VBUS power; a programming USB connector does not establish that capability.
Define whether keyboard plus USB MIDI needs a hub or whether MIDI uses a
separate physical transport. Verify flashing/debug coexistence. Compare
ESP-IDF/std and no_std/esp-hal against actual driver support; neither is chosen
by this roadmap. Do not convert the entire desktop workspace to no_std as a
precondition for learning the device limits.

Primary references checked during planning:

- [Espressif USB host, limitations and HID examples](https://docs.espressif.com/projects/esp-usb/en/latest/esp32s3/usb_host.html).
- [Espressif I2S and DMA guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/peripherals/i2s.html).
- [esp-idf-hal runtime choices](https://github.com/esp-rs/esp-idf-hal).
- [esp-hal targets and no_std scope](https://github.com/esp-rs/esp-hal).

## Internal decision coverage

Existing decisions 0024–0033 cover parts of providers/history/reload, metering,
web/piano roll, pages and keyboard harmony. They do not constitute approval of
a hardware target or portable runtime. New decisions are deliberately Proposed;
the user's authorization to create this plan is not fabricated acceptance of
open architecture questions.

- [34 — Preserve bounded continuous realtime processing](../adr/0034-preserve-bounded-continuous-realtime-processing.md): Proposed.
- [35 — Preserve recoverable project writes](../adr/0035-preserve-recoverable-project-writes.md): Proposed.
- [36 — Expose coherent keyboard composition workflows](../adr/0036-expose-coherent-keyboard-composition-workflows.md): Proposed.
- [37 — Verify user journeys through a real terminal](../adr/0037-verify-user-journeys-through-a-real-terminal.md): Proposed.
- [38 — Share composition state through portable engine boundaries](../adr/0038-share-composition-state-through-portable-engine-boundaries.md): Proposed.
- [39 — Qualify a reference hardware profile before firmware expansion](../adr/0039-qualify-a-reference-hardware-profile-before-firmware-expansion.md): Proposed.
- [40 — Operate standalone through eight knobs and a computer keyboard](../adr/0040-operate-standalone-through-eight-knobs-and-a-computer-keyboard.md): Proposed.
- [41 — Play sample audio within a declared embedded budget](../adr/0041-play-sample-audio-within-a-declared-embedded-budget.md): Proposed.
- [42 — Exchange validated project bundles with standalone storage](../adr/0042-exchange-validated-project-bundles-with-standalone-storage.md): Proposed.
- [43 — Qualify releases against complete instrument journeys](../adr/0043-qualify-releases-against-complete-instrument-journeys.md): Proposed.
- [44 — Synchronize sequencing to MIDI clock](../adr/0044-synchronize-sequencing-to-midi-clock.md): Proposed.

Every active implementation work package has an owning decision, bounded scope,
criteria and dependencies. Deferred enhancements retain GitHub tickets; before
starting one, create/accept its missing decision and queue item rather than
assuming a broad old feature sketch is execution-ready.

## Validation performed in this planning session

- `cargo fmt --all -- --check`: exit 0, no output.
- `cargo test --all-targets --all-features`: initial sandbox run exit 101,
  `test result: FAILED. 489 passed; 7 failed; 0 ignored; 0 measured; 0 filtered out; finished in 1.13s`.
  All seven failures were loopback-bind permission errors in web companion tests.
  Full outside-sandbox rerun exit 0: 965 passed, 0 failed, 0 ignored across 15 suites.
- `cargo clippy --all-targets --all-features -- -D warnings`: exit 0;
  `Finished dev profile [unoptimized + debuginfo] target(s) in 13.46s`
  (Cargo renders `dev` with backticks).
- `scripts/check-rust-file-sizes.sh --top 12`: exit 0;
  `Rust file size check passed with 55 warning(s).` Two exceptions remain.
- `python3 scripts/check_crate_dependencies.py`: exit 0;
  `Crate dependency check passed.`
- `cargo build -p trk-app --bin trk`: exit 0.
- Exploratory ttry harness: exit 0;
  `PASS: real trk PTY startup, help, palette, resize, bounded cleanup`.

No physical ESP32, MIDI/audio device measurements, full composition session,
firmware build, packaging or release soak were performed. Those are named work
packages, not implied passing results. Planning changes do not alter runtime
code and do not resolve the product bugs listed above.

Final consistency checks: local decision numbering/sections/links and dependency
DAG pass (exit 0); remote verification confirms 30 open issues, with 15 created
and all 15 original issues reconciled, correct milestones/dependencies and no
internal decision identifiers in public issue bodies (exit 0).
