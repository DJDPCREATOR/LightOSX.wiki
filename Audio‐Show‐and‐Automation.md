# Audio, Show, and Automation

## Audio & EQ Detection (`Shift+4`)

- **Sources:** Mic / Sound Input (line-in, Stereo Mix, virtual cables, Linux Monitor), `Capture System Audio` (Windows loopback), `Capture Tab / Window / Screen`.
- **Multi-input mixing:** `+ Add input`, per-input level, mute, `Send to speakers`, output device selector & volume.
- **6 frequency bands:** sub, bass, low-mid, mid, high-mid, high — each with configurable reactions (colour, pulse, flash, blinder, trigger pad, etc.), auto-thresholds, and room noise gate.
- **Analysis:** Silence blackout, song-structure tracker, BPM detection, auto-level. Meters run on a dedicated `requestAnimationFrame` loop (~51 fps measured).
- **Platform notes:**
  - Windows Rekordbox / DJ controllers using exclusive-mode audio lock trigger *"Audio error: device in use"* — switch Windows output via `Ctrl+Win+V`.
  - macOS system audio capture requires **macOS 13+** (otherwise use a loopback device such as BlackHole).

## Chase Manager & Generator (`Shift+5`)

- **Step-based chases:** Colour, level, strobe, optional fade, moving-head pattern. Controls for BPM, beats/step, wave, depth, fade, spread, direction, and master.
- **Spread order:** `Patch order` or Stage positions (left-to-right, right-to-left, back-to-front, front-to-back, centre-outwards, outside-inwards).
- **Offline language engine** (+ optional local AI model on desktop): Supports **scenes and layers** (`then`, `when the drop hits`, `after the drop`) and fixture targeting by name, group, kind, side, or row.
- **Moving-head patterns:** circle, square, triangle, figure 8, diamond, left-right, up-down, random.
- **Laser patterns:** 16 built-in patterns (including scissors, sweep, fan, etc.).
- **Strobe modes:** **Exact Hz** (default) or **Even beat**.

## DJ Pads (`Shift+6`)

- **Pad types:** Hold or Latch (colour, scene, macro, moving-head pattern, Show action, Blackout).
- **Default banks (32 pads each):**
  - **A:** *"Colours & effects"*
  - **B:** *"More colours"* (32-hue rainbow)
  - **C:** *"Moving heads"*
- **Choke groups:** Unlimited, multiple per pad, displayed with badge numbers.
- **Fade slider:** `0.0–5.0 s` crossfade for Latch colour/scene pads.
- **Management:** Edit banks / Edit pads modes (hide editing while performing), Find box + last-triggered outline, Export/Import pads (`.json` with regenerated IDs), swipe-safe touch handling.

## Show Timeline (`Shift+7`)

Rekordbox-style timeline with 4 sub-menus:

1. **Timeline** — Lanes, clips, waveform, moving heads, blackouts.
2. **Queue & library** — Album art, BPM, key columns (letters / `8A` / both), tag reading & key detection.
3. **Pads & ambient** — Looping audio/video ambient channel with fade, volume, ducking under songs, Test button.
4. **Options** — Mood, colours, flashes, strobe, Regenerate clips. Includes *"Repeats: step up each time"* for escalating drops.

## MIDI Control (`Shift+8`)

- **Learnable targets:** Pads, Hold/Latch switches, Simple Desk faders, Virtual dimmers, grand master, tap tempo, bank switching.
- **Mapping modes:**
  - **Both ways** (default)
  - **Learn each pad**
  - **Bank pad positions** (controller pad *N* triggers position *N* of active bank)
- **Utilities:** MIDI monitor, stale-mapping warnings, `Rescan & enable all inputs`.
- **Connect guard:** The first reading of mapped controls within **4 seconds** of MIDI connect is ignored to avoid start-up false triggers.