# Screens and Lasers

## Screens (Virtual Video Fixtures)

- **Modes:** Colour, audio bars, image/logo, text (or current Show song), looping video, gradient, strobe, clone, **Laser (projector)**, **Chase cells** (virtual fixtures across a screen), **Video wall** (multi-monitor spanning by wall name and grid coordinates).
- **Pixel matrix:** Auto pixel count matching screen shape/resolution, or manual up to **`256 × 144`**.
  - Pixel shapes: square, circle, diamond, wide/tall rectangle, hexagon, triangle, star, ring, plus.
  - Built-in patterns: rainbow, plasma, scanning bar, sparkle, digital rain, fire, checkerboard, ripples, colour wash.
  - Shapes: circle, ring, square, diamond, triangle, heart, star, cross, arrow.
  - Features: Image-to-pixels, scrolling text, audio reactivity (brightness/bass/kick/EQ/speed).
  - Optional **DMX RGB output** (zig-zag option, 170 pixels/universe).
- **Helpers:** `Screens to pad`, `Identify screens` (8 s overlay).
- **Browser note:** In the single-file HTML version, screen and ambient video file paths must be re-selected after restarting.

## Lasers

- **DMX laser profiles:** Generic `4 / 7 / 10 / 14 / 20`-ch profiles or custom laser channel roles, plus the Laser settings panel in **Fixtures**.
- **Built-in patterns:** 16 patterns (including scissors, sweep, fan, etc.).
- **Direct / Network DACs:**
  - **Ether Dream** — TCP `7765`, discovery UDP `7654` (desktop only).
  - **LaserCube** — UDP `45457` (commands), `45458` (data) (desktop only; framing fixed in `2.14.0`).
  - **IDN** — UDP `7255` (desktop only; framing fixed in `2.14.0`).
  - **Helios** — USB via WebUSB (browser/Electron) or `libusb` (native).
- **Laser WebSocket bridge + zone:** Included as a built-in core plugin.

## Laser Safety Warnings

- Network laser output is **disarmed at every start** and auto-stops after **4 seconds** without frames in the native build.
- Documentation explicitly warns that the **no-laser zone feature is NOT a laser safety device**.
- All direct laser DACs (Ether Dream, LaserCube, IDN, Helios) are marked **untested on real hardware** in `RELEASE-NOTES.md`.