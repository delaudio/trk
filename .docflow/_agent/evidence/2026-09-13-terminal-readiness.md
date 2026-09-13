# Terminal readiness exploratory evidence

This smoke exercises a stopped application only; it is not a release test.
The temporary harness used ttry revision `4eebc904083d3fe3b2950659e287d8990c42c0bb`.
Use an isolated Cargo project with a ttry dependency, an empty config and the
built trk binary. The absolute paths below record the actual local experiment;
replace them when reproducing.

```rust
use ttry::{LaunchOptions,TuiSession};
use std::time::Duration;
fn settle(s: &TuiSession) {
 let deadline=std::time::Instant::now()+Duration::from_secs(5);
 while std::time::Instant::now()<deadline {let v=s.screen().version(); if !s.screen().wait_for_change(v,Duration::from_millis(150)){ return; }}
 panic!("screen did not settle");
}
fn main() -> ttry::Result<()> {
 let s = TuiSession::launch(LaunchOptions::new("/Users/fdg/dev/current/trk/target/debug/trk").cwd("/tmp/trk-ttry-audit").arg("--config").arg("/tmp/trk-ttry-audit/config.toml").env("TERM","xterm-256color").size(120,40))?;
 s.wait_for_text("trk",Duration::from_secs(10))?;
 settle(&s);
 std::fs::write("/tmp/trk-ttry-audit/startup.txt",s.screen().text()).unwrap();
 s.keyboard().press("?")?;
 s.wait_for_text("Help: Basics",Duration::from_secs(5))?;
 settle(&s);
 std::fs::write("/tmp/trk-ttry-audit/help.txt",s.screen().text()).unwrap();
 s.keyboard().press("Escape")?;
 settle(&s);
 s.wait_for_text("NORMAL |",Duration::from_secs(5))?;
 s.keyboard().press("ctrl+p")?;
 s.wait_for_text("Command Palette",Duration::from_secs(5))?;
 settle(&s);
 std::fs::write("/tmp/trk-ttry-audit/palette.txt",s.screen().text()).unwrap();
 s.keyboard().press("Escape")?;
 settle(&s);
 s.wait_for_text("NORMAL |",Duration::from_secs(5))?;
 s.resize(80,24)?;
 settle(&s);
 s.keyboard().press("?")?;
 s.wait_for_text("Help: Basics",Duration::from_secs(5))?;
 settle(&s);
 std::fs::write("/tmp/trk-ttry-audit/compact-help.txt",s.screen().text()).unwrap();
 s.close()?;
 println!("PASS: real trk PTY startup, help, palette, resize, bounded cleanup");
 Ok(())
}
```

Result (exit 0):

```text
PASS: real trk PTY startup, help, palette, resize, bounded cleanup
```

Stable startup capture (120x40):

```text
┌ trk ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ [▷] [■] [●×] BPM:120 LPB:4 STOPPED PAT:01 ROW:0000/0000  Sync: Internal                                              │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────────────────┐┌───────────────────┐┌──────────────────┐
│-18dB       50       100       200       500       1K       2K       5K      ││+L        ╲      +R││MIDI MAP×         │
│-36dB   · · · · · · · · · · · · · · · · · · · · · · · · · · · · ·            ││     ╲    ╱        ││ 1 2 3 4 5 6 7 8  │
│-72dB   · · · · · · · · · · · · · · · · · · · · · · · · · · · · ·            ││+R     ╲╱      -L  ││                  │
│                                                                             ││                   ││                  │
└─────────────────────────────────────────────────────────────────────────────┘└───────────────────┘└──────────────────┘
┌ UTIL ───────┐┌ Pattern Editor: Pattern 01 | rows=64 | tracks=4 ────────────────┐┌ Instrument Properties ─────────────┐
│UTIL         ││        Drums        Bass        Lead        Pad                 ││ Songs  Instr.  Samples  Other×     │
│             ││     Note Ins FX Note Ins FX Note Ins FX Note Ins FX             ││                                    │
│BPM       120││ 0000 --- 00 --   --- 00 --   --- 00 --   --- 00 --   0000       ││Name      Untitled                  │
│LPB       4  ││ 0001 --- 00 --   --- 00 --   --- 00 --   --- 00 --   0001       ││Path      ~/Music/DemoSong/         │
│OCT       4  ││ 0002 --- 00 --   --- 00 --   --- 00 --   --- 00 --   0002       ││Format    Renoise Song              │
│--   --      ││ 0003 --- 00 --   --- 00 --   --- 00 --   --- 00 --   0003       ││Time Base Beats                     │
│             ││ 0004 --- 00 --   --- 00 --   --- 00 --   --- 00 --   0004       ││Speed     6x                        │
│Follow       ││ 0005 --- 00 --   --- 00 --   --- 00 --   --- 00 --   0005       ││Edit Mode Pattern                   │
│  Pattern    ││ 0006 --- 00 --   --- 00 --   --- 00 --   --- 00 --   0006       ││                                    │
│Scroll       ││ 0007 --- 00 --   --- 00 --   --- 00 --   --- 00 --   0007       ││BROWSER                             │
│  Page       ││ 0008 --- 00 --   --- 00 --   --- 00 --   --- 00 --   0008       ││~/Music/DemoSong/                   │
│             ││ 0009 --- 00 --   --- 00 --   --- 00 --   --- 00 --   0009       ││▾ Samples                           │
│Edit Step 1  ││ 0010 --- 00 --   --- 00 --   --- 00 --   --- 00 --   0010       ││▾ Songs                             │
│             ││ 0011 --- 00 --   --- 00 --   --- 00 --   --- 00 --   0011       ││  ▹ Pattern 01                      │
│             ││ 0012 --- 00 --   --- 00 --   --- 00 --   --- 00 --   0012       ││                                    │
│             ││ 0013 --- 00 --   --- 00 --   --- 00 --   --- 00 --   0013       ││                                    │
│             ││ 0014 --- 00 --   --- 00 --   --- 00 --   --- 00 --   0014       ││                                    │
│             ││ 0015 --- 00 --   --- 00 --   --- 00 --   --- 00 --   0015       ││                                    │
└─────────────┘└─────────────────────────────────────────────────────────────────┘└────────────────────────────────────┘
┌ Effects (Track) ──────────┐┌ Track Mixer ──────────────────┐┌ VU / Levels ─────────┐┌ Device Chain ──────────────────┐
│#  Effect                  ││Name      Drums                ││        L        R    ││01 --                           │
│01 --                      ││Routing   Master               ││  0 │        │     -1.││02 --                           │
│02 --                      ││Panning  ██████────── +0.00    ││ -6 ██░░░░░░░░        ││03 --                           │
│03 --                      ││Volume   ██████────── +1.00    ││-12 ██░░░░░░░░        ││04 --                           │
│04 --                      ││Width    ██████────── +1.00    ││-48      -3.4 dB  -3.1││05 --                           │
│05 --                      ││Delay     0.000 ms             ││                      ││06 --                           │
│06 --                      ││M  S  [ ]  P  G  >>            ││                      ││                                │
│                           ││                               ││                      ││                                │
└───────────────────────────┘└───────────────────────────────┘└──────────────────────┘└────────────────────────────────┘
 NORMAL | Step 1 | Ctrl+P Palette | H Help | Space Play/Stop | b Web | v History | Enter Row | Shift+Enter Seq | L Loop
```

Stable compact help capture (80x24):

```text
┌ trk ─────────────────────────────────────────────────────────────────────────┐
│ ┌ Help: Basics 1/2 ────────────────────────────────────────────────────────┐ │
└─│ Basics  |  Editing  |  Sampler  |  MIDI  |  Commands            [ Close ]│─┘
┌ │ Tab/Right next page   Shift+Tab/Left previous page   Up/Down scroll      │|┐
│>│Global                                                                   ▲│B│
│ │  Ctrl+P Command Palette   ?/H Help   :h/:help Help   q Quit   Space     █│ │
│ │Play/Stop                                                                █│ │
│ │  Shift+Space Start                                                      █│ │
│ │  Enter Play Row   Shift+Enter Play Sequence From Cursor   L Loop   F8   █│ │
│ │Stop                                                                     █│ │
│ │  b Web Companion   e External Editor                                    █│ │
│ │  K Scale Lock toggle   :scale ROOT MODE configures root and mode        █│ │
│ │  1-6/F1-F6 Parameter Pages   repeat page for deep editor                █│─┘
│ │  Normal: Shift+S Temp Save   Shift+R Reload next beat   Shift+1..8 Mute ║│─┐
└─│  F7 Sequence View   F9 Track View   F10 Pattern View   Ctrl+J Sampler   ║│ │
┌ │View                                                                     ║│ │
│>│  :t Tracker   :p Patterns   :se Sequence   :tr Tracks   :sa Sampler     ║│1│
│ │:web Companion                                                           ║│ │
│ │  Esc returns from focused views                                         ║│ │
│ │  :play pattern from start   :play sequence arrangement                  ║│ │
│ │  Ctrl+S Save   Ctrl+Shift+S Save As   Ctrl+Z Undo   Ctrl+Y Redo         ║│ │
│ │Ctrl+Arrows BPM/LPB                                                      ▼│ │
└─└──────────────────────────────────────────────────────────────────────────┘─┘
 HELP | Step 1 | Ctrl+P Palette | H Help | Space Play/Stop | b Web | v History
```
