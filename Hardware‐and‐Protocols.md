# Hardware and Protocols

## DMX Universes

- Default: **8 universes**.
- Configurable range: **`1–1024` universes** (`Apply and restart`).

## Protocol & Port Reference

| Function | Protocol / Port | Scope & Details |
| :--- | :--- | :--- |
| Serial DMX | Open DMX (break + data, **`250000` baud**) & DMX Pro framing | Dedicated native thread/helper on desktop; default **`40 Hz`** (presets `14, 20, 30, 40, 44`). Per-interface BREAK, MAB, RTS, channels/frame. |
| Art-Net | **UDP `6454`** | Universes `0–32767` (15-bit port address). Multi-sender merge (**HTP**, **LTP**, **Primary/Backup** 2.5 s failover), ArtPoll, ArtAddress, ArtIpProg, ArtSync, ArtTimeCode (`24/25/30` fps in/out), ArtTrigger & ArtCommand in/out, `.lxrec` recorder/player (up to 32 universes, 30 fps, ~40 MB). |
| sACN (E1.31) | **UDP `5568`** | Multicast `239.255.x.y`; priority compared first when merging. |
| DDP | **UDP `4048`** | **Desktop only** (`2.14.0`); offset = `universe × 512`. |
| WLED UDP realtime | **UDP `21324`** | **Desktop only** (`2.14.0`); DNRGB, 170 LEDs/universe. |
| OSC input | **UDP `8000`** (default) | **Desktop only** (`2.14.0`). See [[Integrations-and-API]]. |
| Home Assistant API | **TCP `8765`** | **Desktop only**. See [[Integrations-and-API]]. |
| OpenRGB | **TCP `6742`** | **Desktop only**; OpenRGB SDK Server. |
| Ableton Link | **UDP multicast `224.76.78.75:20808`** | Desktop plugin (`GPL-2.0-or-later` code); tempo/beat sync + nudge. |
| Ether Dream laser | **TCP `7765`**, discovery **UDP `7654`** | **Desktop only**; armed switch off at every start. |
| LaserCube | **UDP `45457`** (cmd), **`45458`** (data) | **Desktop only**; framing fixed in `2.14.0`. |
| IDN laser | **UDP `7255`** | **Desktop only**; framing fixed in `2.14.0`. |
| Helios laser | USB | WebUSB (browser/Electron) or `libusb` (native). |
| uDMX | USB | Requires WinUSB-compatible driver on Windows native build. |
| Bluetooth LED strips | Web Bluetooth (BLE) / native BLE | ELK-BLEDOM, Triones/Magic Home & similar. Blackout repeats black frame ~3 s. One active connection at a time (close phone apps first). |

## Supported Hardware Categories

- **Serial / USB DMX:** Open DMX style, ENTTEC Open DMX USB, ENTTEC PRO, DMXking, generic FTDI, other serial adapters.
- **USB DMX / Laser:** uDMX, Helios laser.
- **Network / Visualizers:** Art-Net / sACN nodes, ESP32/WLED/Arduino/Raspberry Pi pixel controllers, OpenRGB hardware, Ether Dream / LaserCube / IDN network lasers, Capture, Depence, WYSIWYG, TouchDesigner, MadMapper, Resolume, Pangolin BEYOND.

## USB Vendor/Product IDs (VID/PID)

Exact inline hex VID/PID filters and low-level DMX framing byte constants were not readable via web preview from the repository's HTML/zip files. Verify locally before publishing exact values:

| Device / Chipset | VID | PID | Source File to Check |
| :--- | :--- | :--- | :--- |
| ENTTEC Open DMX / FTDI | `[VERIFY LOCALLY IN LightOSX-DJDP_dev.html]` | `[VERIFY LOCALLY IN LightOSX-DJDP_dev.html]` | `LightOSX-DJDP_dev.html` |
| ENTTEC PRO / DMXking | `[VERIFY LOCALLY IN LightOSX-DJDP_dev.html]` | `[VERIFY LOCALLY IN LightOSX-DJDP_dev.html]` | `LightOSX-DJDP_dev.html` |
| uDMX | `[VERIFY LOCALLY IN LightOSX-DJDP_dev.html]` | `[VERIFY LOCALLY IN LightOSX-DJDP_dev.html]` | `LightOSX-DJDP_dev.html` / `LightOSX-DJDP-Desktop-source.zip` |
| Helios laser | `[VERIFY LOCALLY IN LightOSX-DJDP_dev.html]` | `[VERIFY LOCALLY IN LightOSX-DJDP_dev.html]` | `LightOSX-DJDP_dev.html` / `LightOSX-DJDP-Desktop-source.zip` |

## Explicitly Unsupported Protocols & Features

- `KiNET` (packet format unverified)
- `ArtRdm`
- `ArtVlc`
- `ArtFirmwareMaster`
- Standalone SD-card recorder/player
- `MIDI clock tempo sync` (added in `1.8.0`, removed in `1.9.0`)
- `sACN priority control`