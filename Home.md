# LightOSX Wiki

**LightOSX** is a 100% offline, single-file HTML5 DMX & MIDI performance controller using native Web Serial, WebUSB, and Web Audio APIs, accompanied by Electron and Tauri 2 desktop builds.

> **Real-World Testing Disclaimer:** Per `RELEASE-NOTES.md`, *"Nothing in LightOSX has been used at a real show yet."* Most testing was performed on Linux under `xvfb` and on one Windows laptop with simulated devices. See [[Troubleshooting-and-Limitations]] for the full untested hardware list.

## Current Versions (Tag `v2.14.0__v3.0.0-alpha.6`, 16 Dec 2026)

| Edition | Version | Runtime / Size | Notes |
| :--- | :--- | :--- | :--- |
| **Desktop Stable** | `2.14.0` | Electron `44.7.0` (~130 MB) | Windows x64, Linux x64 (`AppImage` / portable `.tar.gz`), macOS arm64 & x64 zips |
| **Native Preview** | `3.0.0-alpha.6` | Rust / Tauri 2 (~9 MB binary / ~4 MB zip) | Uses WebView2 (Windows) or WebKitGTK (Linux); **no native macOS build** |
| **Single-File Browser** | `2.14.0` | `LightOSX-DJDP.html` (959 KB minified) | Built from `LightOSX-DJDP_dev.html` (1.17 MB); requires Chrome, Edge, or Brave |

**Versioning Scheme:** New features increment the middle number (`2.1.1 → 2.2.0`); fixes increment the last number (`2.1.1 → 2.1.2`).

## Repository Files (`main` branch)

- `LightOSX-DJDP.html` — Minified, self-contained single-file browser app (`terser` + `clean-css` via `tools/minify.js`).
- `LightOSX-DJDP_dev.html` — Unminified HTML source of the single-file app.
- `LightOSX-DJDP-Desktop-source.zip` — Electron desktop source archive (`main.js`, `preload.js`, `openrgb.js`, `dmxworker.js`, `laserdac.js`, `linkpeer.js`, HTML file, and build scripts `prep-electron2.py`, `tools\win-pack.ps1`, `pack-win-mac.ps1`, `pack-linux.sh`).
- `README.md` — Desktop overview, run/build instructions, OpenRGB & BLE setup, screen outputs.
- `USER-GUIDE.md` — Full 16-section manual matching `2.14.0`.
- `RELEASE-NOTES.md` — Changelog and testing status history (`1.0.0`–`2.14.0`).

## Wiki Contents

- [[Installation-and-Setup]] — Downloads, OS permissions, unsigned binary steps, portable mode, browser bridge
- [[Control-Surface-Guide]] — All 8 tabs (`Shift+1`–`Shift+8`), top bar, keyboard shortcuts, look & feel
- [[Hardware-and-Protocols]] — Serial DMX, Art-Net, sACN, DDP, WLED, OSC, BLE, lasers, ports & unsupported protocols
- [[Audio-Show-and-Automation]] — 6-band EQ, multi-input audio, Chase generator, DJ Pads, Show timeline, Web MIDI
- [[Screens-and-Lasers]] — Virtual video fixtures, pixel matrix, laser profiles & safety notes
- [[Integrations-and-API]] — Home Assistant REST API, OSC addresses, OpenRGB, Ableton Link, GitHub Gist sync
- [[Plugins-and-Extensions]] — Plugin API `2.2`, built-in plugins, examples & security model
- [[Troubleshooting-and-Limitations]] — Untested hardware checklist, platform quirks, reliability & crash recovery

**Project Website:** [sites.google.com/view/lighosx/](https://sites.google.com/view/lighosx/)