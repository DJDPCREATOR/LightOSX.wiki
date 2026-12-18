# Control Surface Guide

## Top Bar & Global Controls

- **Connection pill** — Displays current interface connection status.
- **Blackout** — Cuts live output. (Fixture `Find` overrides Blackout and silence blackout.)
- **Audio to lights** (`🎧`) — Global On/Off toggle for audio reactivity.
- **What is driving the lights** (`💡 n`) — Lists active output sources with per-source **Stop** and **Stop everything**.
- **Undo / Redo** (`↶` / `↷`) — 40 steps saved across settings. **Note:** Undo/Redo triggers a brief window reload (Home Assistant API returns `503` during reload).
- **Full screen** (`F11`) and **Settings** (gear icon).
- **Preview bar** — Colour-only dots representing each patched light.
- **Start-up guard (2.10.0):** Non-manual pad presses (MIDI, audio, scripts) are ignored for the first **8 seconds** after start-up, displaying a notice naming the pad and source.

## Main Tabs (`Shift+1`–`Shift+8`)

1. **Simple Desk (`Shift+1`)** — One fader per DMX channel, universe selector, `Faders/page` (`4–512`; presets `8, 12, 16, 24, 32, 48, 64, 96, 128, 256, 512` + custom saved presets), group masters with `0/100` buttons, `Snapshot to Pad`, custom pages (`★`), and the **`Virtual dimmers`** last page (master dimmers for fixtures without a dimmer channel; MIDI-mappable; double-click label to turn cap off).
2. **Fixtures (`Shift+2`)** — **Modern layout** (default in `2.14.0`, group sidebar/top bar) or **Classic layout** (group cards). Add fixtures via brand/model/mode or custom profile, `Next free address`, `+ Screen`, `+ Group`. Per-group name/icon (40 icons, 1–2 chars, or 96 px image), drag-and-drop & multi-select bulk move/remove/unpatch, Compact/Expanded cards, per-card width (`⇔`), `Per row` (`Auto`, `1–8`). Group behaviours: `Follows` (Mirror/Opposite for colour and pan/tilt), `Alternate`, `Flip`, `All main`. Per-fixture Master dimmer (`☀`), `Find` (`◎` hold for full white overriding Blackout & silence blackout), red overlap warnings + auto-fix. Includes laser profiles (`4/7/10/14/20`-ch or custom roles) and Laser settings panel.
3. **Stage (`Shift+3`)** — Sub-tabs: **`DMX 512`** (opens first; live patched/free summary, violet outlines for 6+ ch fixtures, configurable rows/cols, Cell size `Small / Large / Extra large / Huge`) and **`Stage`** (becomes **`2D stage`** / **`3D stage`** when the 3D plugin is enabled). Multiple stages, universe filter, custom background, text labels, `Stage depth (m)` (or Auto 16:9), `Snap`, adjustable grid (default `40 × 20`), `Auto-arrange`, `Auto-groups...` (Left/Right, Back/Front, columns, rows, corners, Inner/Outer, Automatic, or k-means `Clusters by position` `2–24`). Multi-select box / Shift-click / Ctrl-click, Rotate (`⟳ 90°`), shadow-casting Walls & Boxes, beam length (m), angle limits, Aim direction & Tilt (`0–180°`, straight up = `180°`) with optional ceiling, 3D camera presets (Front, Top, DJ Booth POV, Orbit), 3D grid, touch gestures (pinch zoom, two-finger turn, Height drag mode, `−`/`+` steppers), `Back up stage / Restore stage`.
4. **Audio & EQ Detection (`Shift+4`)** — Multi-input mixing, 6 frequency bands, BPM/song structure, silence blackout. See [[Audio-Show-and-Automation]].
5. **Chase Manager & Generator (`Shift+5`)** — Step-based chases, offline language engine, moving-head & laser patterns. See [[Audio-Show-and-Automation]].
6. **DJ Pads (`Shift+6`)** — Banks A/B/C (32 pads each), Hold/Latch, choke groups, crossfade. See [[Audio-Show-and-Automation]].
7. **Show (`Shift+7`)** — Timeline, Queue & library, Pads & ambient, Options. See [[Audio-Show-and-Automation]].
8. **MIDI Control (`Shift+8`)** — Web MIDI learn, 3 mapping modes, monitor, 4 s connect guard. See [[Audio-Show-and-Automation]].

## Look, Feel & Display Settings

- **Touch / Mouse split:** `Touch look` / `Mouse look` × `Touch feel` / `Mouse feel`.
- **Interface size:** `10%–300%`, with auto fit-to-window.
- **Interface refresh presets:** `Smooth 60`, `Balanced 30`, `Power saver 20`.
- **Developer mode:** Displays DMX stats bar and FPS/Loop counters.

## Keyboard Shortcuts

Shortcuts are disabled whenever focus is inside text inputs, dropdowns, editable fields, or during IME composition.

| Scope | Shortcut | Action |
| :--- | :--- | :--- |
| Tabs | `Shift+1`–`Shift+8` | Switch directly to tab 1–8 |
| Tabs | `Shift+Left` / `Shift+Right` | Previous / next tab |
| DJ Pads | `1–8`, `Q–I`, `A–K`, `Z–,` | Trigger pads by row |
| DJ Pads | `[` / `]` | Switch banks |
| DJ Pads | `=` | Pad-only fullscreen |
| DJ Pads | `Alt+pad key` or `Shift+click` | Toggle Hold / Latch |
| DJ Pads | Hover + `Delete` | Remove pad |
| Global / Show | `Space` | Tap tempo (outside Show) / Play-Pause (in Show) |
| Show | `Left` / `Right` | Seek 5 s backward / forward |
| Show | `,` / `.` | Previous / next timeline |
| History | `Ctrl+Z` / `Ctrl+Y` / `Ctrl+Shift+Z` (`Cmd` on Mac) | Undo / Redo (brief reload) |
| Window | `F11` | Toggle fullscreen |
| Window | `Ctrl+W` / `Esc` | Close screen window |