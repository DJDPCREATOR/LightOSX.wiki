# Installation and Setup

LightOSX runs as an Electron desktop app (`2.14.0`), a Tauri 2 native preview (`3.0.0-alpha.6`), or a single self-contained HTML file (`LightOSX-DJDP.html`).

## Desktop Packages

- **Windows 10/11 (x64):** Electron zip (`2.14.0`) or native Tauri 2 zip (`LightOSX-3.0.0-alpha.6-native-win-x64.zip`).
  - Binaries are **unsigned** — Windows SmartScreen will display a warning on first launch.
  - Native preview `3.0.0-alpha.6` requires **WebView2**.
  - **uDMX** requires a **WinUSB-compatible driver** on the Windows native build.
- **Linux (x64):** `LightOSX-DJDP-Desktop-2.14.0-Linux-x86_64.AppImage`, `LightOSX-DJDP-Desktop-2.14.0-Linux-x64-portable.tar.gz`, or `LightOSX-3.0.0-alpha.6-native-linux-x64.tar.gz`.
  - Serial DMX access: add your user to the `dialout` group (`sudo usermod -aG dialout $USER`; on Arch Linux use `uucp`), then log out and back in.
  - Bluetooth LED strips (BLE) require **BlueZ**.
  - Native preview `3.0.0-alpha.6` requires `libwebkit2gtk-4.1-0` and `libgtk-3-0`.
- **macOS (arm64 / x64):** Electron zip (`2.14.0`). **No native Tauri 2 macOS build is available.**
  - Apps are **unsigned** — remove quarantine (`xattr -dr com.apple.quarantine <app>`) or right-click → **Open**.
  - System audio capture requires **macOS 13+**. On older versions, use a loopback device such as BlackHole.

> **Launch Note:** Per `RELEASE-NOTES.md`, the `2.14.0` Linux and macOS Electron packages were only repacked and not launched before release.

## Single-File Browser Mode (`LightOSX-DJDP.html`)

- Supported browsers: **Chrome, Edge, or Brave** (required for Web Serial, WebUSB, Web Bluetooth, and Web MIDI).
- An inline **Web Worker timer** prevents background tab throttling.
- **Network protocols require a local bridge:** Browsers cannot open raw UDP/TCP sockets directly. To use Art-Net or sACN from the HTML file, run one of the release helper assets alongside it:
  - `bridge.py` (Python standard library)
  - `bridge.js` (Node.js)
  - Both stream over WebSocket with an HTTP fallback.
- Desktop-only features unavailable in browser mode: DDP, WLED UDP realtime, OSC input, Home Assistant API, OpenRGB, Ableton Link, and native laser drivers.
- Screen and ambient video file paths must be re-selected after restarting the browser version.

## Portable Mode & Settings Storage

- By default, desktop settings are saved to `LightOSX-settings.json` using atomic temp-file renames.
- Place an empty `portable.txt` file next to the executable to enable **USB portable mode**, storing data inside `LightOSX-data/`.
- Diagnostic logs are written to `LightOSX-log.txt` (capped at **400 KB**).

## Building from Source

- **HTML app:** Minified from `LightOSX-DJDP_dev.html` to `LightOSX-DJDP.html` using `terser` and `clean-css` via `tools/minify.js`.
- **Electron desktop:** Source is packaged in `LightOSX-DJDP-Desktop-source.zip` with build scripts `prep-electron2.py`, `tools\win-pack.ps1`, `pack-win-mac.ps1`, and `pack-linux.sh`.
- **Native preview:** Source is in `LightOSX-3.0.0-alpha.6-native-source.zip`.