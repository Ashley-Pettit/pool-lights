# Pool lights

Phone app for changing the colour of Aqua-Quip Evo (InstaTouch enabled) pool lights.

Live: https://ashley-pettit.github.io/pool-lights/

## What it does

- Pick one of 7 colours, 6 light shows or 16 custom palette colours.
- Works out the quickest route from the current colour (forward flicks, or a reset to Blue first).
- **Wall switch mode:** big OFF and ON prompts with beeps and spoken cues, timed to Aqua-Quip's rules.
- **Wi-Fi plug mode:** switches the power itself through the Shelly Cloud API or any pair of webhooks (Home Assistant and others).
- **Kogan SmarterHome power board:** runs one Tap-to-Run scene per colour through Siri Shortcuts, with the exact steps for each scene and the socket used.
- **iPhone Shortcuts mode:** the same idea for Smart Life, Arlec or Tapo plugs.
- Spoken cues in the Kokoro "bf_emma" voice (audio/emma), recorded at speed 1.13.
- Remembers which mode the lights are in, and can be installed to the home screen.
- Swipe a panel down to close it. When installed, pull down to refresh.

## How the lights work

The lights change mode based on how long their power is off:

| Off for | Result |
| --- | --- |
| 2 to 5 s | Next mode (14 in a loop) |
| 5 to 8 s | All lights reset to Blue, in sync |
| Over 8 s | Comes back in the last mode |
| 10 s+ in mode 14 | Saves the palette colour showing when switched off |

Palette timings come from Aqua-Quip's InstaTouch wall switch guide.

## Files

- `index.html` – the whole app
- `sw.js`, `manifest.webmanifest` – home screen install and offline use
- `icon.svg` – the app icon; `tools/art.html` renders it to the PNG icons and the `og-v2.png` share image
- `audio/emma/` – spoken cues

Plug settings are saved in the browser on each device only.
