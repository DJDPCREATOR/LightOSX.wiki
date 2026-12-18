# Troubleshooting and Limitations

## Real-World Testing Status (`RELEASE-NOTES.md`)

*"Nothing in LightOSX has been used at a real show yet."* Almost all testing was performed on Linux under `xvfb` and on one Windows laptop using simulated senders, receivers, and devices.

**Specifically untested on real hardware:**

- LaserCube, IDN, Ether Dream, Helios
- uDMX
- WLED / DDP
- OpenRGB
- Ableton Live / Link
- Companion / Stream Deck
- Real haze machines
- Real OSC apps
- Multi-monitor video walls
- Real touch screens
- 24h+ soak runs

Additionally, the `2.14.0` Linux and macOS Electron packages were only repacked and **not launched**.

## Reliability & Recovery Features (`2.13.0`)

- **Hang watchdog:** Auto-reloads after ~45 s UI freeze.
- **Memory safety valve:** 3 GB ceiling.
- **Health log:** Logs a status line every 10 minutes to `LightOSX-log.txt` (400 KB cap).
- **Art-Net cleanup:** Removes stale senders after 1 minute.
- **Auto-reconnect:** Exponential backoff up to **8 seconds**.
- **Runtime stability:** Single-instance lock, wake-lock, and disabled background throttling.
- **Native preview note (`3.0.0-alpha.6`):** Electron crash recovery is only partially ported (page watchdog exists).

## Common Quirks & Fixes

- **Windows *"Audio error: device in use"*:** Caused by Rekordbox or DJ controllers locking audio in exclusive mode. Switch Windows audio output via `Ctrl+Win+V`.
- **Undo/Redo triggers a brief window reload:** Expected behaviour; the Home Assistant API intentionally returns `503` during the reload.
- **Pads ignored right after launch or MIDI connect:** Expected safety guards — **8 s start-up guard** ignores non-manual pad presses (MIDI/audio/scripts), and **4 s MIDI connect guard** ignores initial readings of mapped controls.
- **BLE strips won't connect:** Only one active BLE connection is supported at a time — close manufacturer phone apps first. Linux requires BlueZ.
- **Browser video paths lost on restart:** Single-file HTML mode requires re-selecting screen/ambient video files after restarting.
- **Missing desktop features in browser mode:** DDP, WLED UDP realtime, OSC, Home Assistant API, OpenRGB, Ableton Link, and native laser drivers require the desktop app; Art-Net/sACN require `bridge.py` or `bridge.js`.
- **MIDI clock tempo sync missing:** Added in `1.8.0` and intentionally removed in `1.9.0`.
- **Unsigned app warnings:** Windows SmartScreen and macOS Gatekeeper warn on first launch (`xattr -dr com.apple.quarantine` on macOS).
Sources