# ADR Index

Generated from `.docflow/adr/`. Regenerate after adding an ADR or changing ADR
metadata.

| ADR | Title | Status | Date | Owner | Tags |
|---:|---|---|---|---|---|
| 0001 | Record architecture decisions as ADRs | Implemented | 2026-07-24 | default-agent | process, conventions |
| 0002 | Defer plugin hosting | Implemented | 2026-07-24 | default-agent | audio, plugins, post-mvp |
| 0003 | Expose render-owned interaction regions | Implemented | 2026-07-26 | default-agent | tui, ux, input, architecture |
| 0004 | Select rendered pattern cells with the pointer | Implemented | 2026-07-26 | default-agent | tui, ux, input, tracker |
| 0005 | Select visible browser entries with the pointer | Implemented | 2026-07-26 | default-agent | tui, ux, input, browser |
| 0006 | Select composite track rows with the pointer | Implemented | 2026-07-26 | default-agent | tui, ux, input, tracks |
| 0007 | Select composite song slots with the pointer | Implemented | 2026-07-26 | default-agent | tui, ux, input, sequence |
| 0008 | Select pattern manager rows with the pointer | Implemented | 2026-07-26 | default-agent | tui, ux, input, patterns |
| 0009 | Select and play sequence editor rows with the pointer | Implemented | 2026-07-26 | default-agent | tui, ux, input, sequence, playback |
| 0010 | Select and activate command palette entries with the pointer | Implemented | 2026-07-26 | default-agent | tui, ux, input, command-palette, overlay |
| 0011 | Control the Help overlay with the pointer | Implemented | 2026-07-26 | default-agent | tui, ux, input, help, overlay |
| 0012 | Control MIDI Settings with the pointer | Implemented | 2026-07-26 | default-agent | tui, ux, input, midi, overlay |
| 0013 | Activate confirmation dialog actions with the pointer | Implemented | 2026-07-26 | default-agent | tui, ux, input, dialog, overlay |
| 0014 | Control Play and Stop with distinct pointer targets | Implemented | 2026-07-27 | default-agent | tui, ux, input, transport, playback |
| 0015 | Select DSP targets and device rows with the pointer | Implemented | 2026-07-27 | default-agent | tui, ux, input, dsp, audio |
| 0016 | Select DSP parameters and palette entries from rendered rows | Implemented | 2026-07-27 | default-agent | tui, ux, input, dsp, audio, palette |
| 0017 | Control supported sampler actions with the pointer | Implemented | 2026-07-27 | default-agent | tui, ux, input, sampler, waveform |
| 0018 | Distinguish unavailable workspace affordances | Implemented | 2026-07-27 | default-agent | tui, ux, affordance, sampler, workspace |
| 0019 | Compose the transport header by width | Implemented | 2026-07-27 | default-agent | tui, ux, responsive, transport |
| 0020 | Compose contextual status hints by width | Implemented | 2026-07-27 | default-agent | tui, ux, responsive, status, shortcuts |
| 0021 | Route wheel input by rendered region | Implemented | 2026-07-27 | default-agent | tui, ux, input, mouse, scrolling |
| 0022 | Verify pointer dispatch against rendered geometry | Implemented | 2026-07-27 | default-agent | tui, ux, input, mouse, testing, responsive |
| 0023 | Adopt trk as the sole product identity | Implemented | 2026-07-27 | default-agent | identity, naming, repository, migration |
| 0024 | Select AI proposal engines at runtime | Implemented | 2026-08-20 | default-agent | ai, tui, providers, configuration, subprocess |
| 0025 | Browse and restore persistent pattern variations | Implemented | 2026-08-20 | default-agent | history, patterns, persistence, tui, transforms, ai |
| 0026 | Calibrate realtime output with live metering | Implemented | 2026-08-20 | default-agent | audio, dsp, metering, performance, tui |
| 0027 | Edit and hot-reload projects externally | Implemented | 2026-08-20 | default-agent | workflow, editor, persistence, hot-reload, tui |
| 0028 | Expose a local web companion | Implemented | 2026-08-20 | default-agent | web, visualization, transport, audio, tui |
| 0029 | Render audio intensity with terminal-aware color | Implemented | 2026-08-20 | default-agent | tui, color, waveform, metering, sampler, accessibility |
| 0030 | Edit patterns through synchronized piano rolls | Implemented | 2026-08-20 | default-agent | piano-roll, patterns, tui, web, editing, midi, automation |
| 0031 | Live-code patterns with mini-notation | Implemented | 2026-08-20 | default-agent | strudel, live-coding, patterns, parser, transforms, tui, playback |
| 0032 | Control tracks through contextual parameter pages | Implemented | 2026-08-20 | default-agent | performance, tui, parameters, p-locks, sampler, dsp, live |
| 0033 | Lock QWERTY note entry to musical scales | Implemented | 2026-08-21 | default-agent | harmony, scales, chords, qwerty, tui, input, playback |
| 0034 | Preserve bounded continuous realtime processing | Proposed | 2026-09-13 | Codex | audio, realtime |
| 0035 | Preserve recoverable project writes | Proposed | 2026-09-13 | Codex | persistence, recovery |
| 0036 | Expose coherent keyboard composition workflows | Proposed | 2026-09-13 | Codex | ux, keyboard, cli |
| 0037 | Verify user journeys through a real terminal | Proposed | 2026-09-13 | Codex | testing, tui, ttry |
| 0038 | Share composition state through portable engine boundaries | Proposed | 2026-09-13 | Codex | architecture, embedded, session |
| 0039 | Qualify a reference hardware profile before firmware expansion | Proposed | 2026-09-13 | Codex | esp32, hardware, qualification |
| 0040 | Operate standalone through eight knobs and a computer keyboard | Proposed | 2026-09-13 | Codex | esp32, input, display |
| 0041 | Play sample audio within a declared embedded budget | Proposed | 2026-09-13 | Codex | esp32, audio, sampler |
| 0042 | Exchange validated project bundles with standalone storage | Proposed | 2026-09-13 | Codex | projects, assets, storage |
| 0043 | Qualify releases against complete instrument journeys | Proposed | 2026-09-13 | Codex | release, testing, reliability |
| 0044 | Synchronize sequencing to MIDI clock | Proposed | 2026-09-13 | Codex | midi, timing, sync |
