# Plugins and Extensions

Managed under **`Settings > Plugins`** (**Plugin API `2.2`**).

## Built-in Core Plugins (6)

- 3D stage view
- Colour schemes (including True-black OLED & Light)
- Laser pro
- Laser WebSocket bridge + zone
- Quick Groups
- Ableton Link

## Built-in Stage Tab Plugins (19)

- Beat monitor
- Spectrum view
- DMX scope
- Touch pads
- Setlist and notes
- Palette painter
- Set timer
- Fog and haze timer
- Fixture walk test
- Look snapshots
- Live FX
- Auto haze (interval)
- Cue prompter
- DMX monitor
- Stage heatmap
- Companion / Stream Deck bridge
- DIP switch calculator
- Rig tester
- Theme skin

## Release Example Scripts (`v2.14.0__v3.0.0-alpha.6`)

- `example-hello.js`
- `example-laser-driver.js`
- `example-stage-tab.js`

## Security & Import Rules

- **Full access:** Custom `.js` plugins execute with the **same full access as the LightOSX app**. Only load trusted files.
- **Settings import safety:** Importing settings preserves deleted built-in plugins as deleted and keeps third-party file plugins **disabled** until manually re-enabled.