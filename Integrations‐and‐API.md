# Integrations and API

Desktop-only integrations below are unavailable in the single-file browser HTML edition.

## Home Assistant REST API (Desktop Only — TCP `8765`)

- **Authentication:** `Authorization: Bearer KEY` header or `?token=KEY` query parameter.
- **Network requirement:** Requires private-network firewall rules.
- **Reload behaviour:** Returns HTTP **`503`** (not a false `"ok"`) during window reloads (such as Undo/Redo).
- **Template syntax:** Targets **Home Assistant 2026.6+** template syntax.

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/state` | Read current state |
| `GET` | `/api/status` | Read server status |
| `POST` | `/api/pad/<id>/on\|off\|latch` | Trigger / release / latch a pad |
| `POST` | `/api/blackout/on\|off\|latch` | Control Blackout |
| `POST` | `/api/chase/start\|pause\|stop\|toggle` | Control Chase playback |
| `POST` | `/api/master/0-100` | Set grand master level |
| `POST` | `/api/scene` | Body: `{"prompt":"..."}` |

## OSC Input (Desktop Only — Default UDP `8000`)

Supports OSC bundles and the following messages:

- `/pad/ID 1|0`
- `/pad/ID/on|off|toggle`
- `/blackout 1|0|toggle`
- `/master 0..1|0..100`
- `/master/35`
- `/chase/start|stop|pause|toggle`
- `/scene "text"`

## OpenRGB (Desktop Only — TCP `6742`)

Controls PC RGB hardware via the **OpenRGB SDK Server** (`openrgb.js` in desktop source).

## Ableton Link (Desktop Plugin)

- Multicast address: **UDP `224.76.78.75:20808`**.
- Provides tempo & beat sync plus nudge.
- Licensed code note: **`GPL-2.0-or-later`** (desktop plugin).

## GitHub Gist Private Cloud Sync

- Optional sync for LightOSX settings.
- Uses a GitHub token with **`gist` scope only**.
- The token is stored **locally on the computer only** and is excluded from exported backups and cloud copies.