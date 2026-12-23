# Pool lights

Change the colour of your pool lights from your phone. Pick a colour and the app tells you exactly when to switch the lights off and on to get there.

It works with **Aqua-Quip Evo** pool lights (the InstaTouch kind).

## Get started

There's nothing to install.

1. [Open Pool lights](https://ashley-pettit.github.io/pool-lights/) on your phone.
2. Pick the colour you want.
3. Press **Start**, stand at the light switch and follow the big **OFF** and **ON** prompts. It talks and beeps too, so you don't have to watch the screen.

**Want it on your phone like a normal app?** Open the link on your phone. On iPhone, tap **Share**, then **Add to Home Screen**. On Android, open the browser menu and tap **Add to Home screen**.

## Want it to do the switching for you?

If your pool lights run through a Wi-Fi plug, the app can do it hands-free. Setting that up is a bit fiddly, so let Claude walk you through it. Paste this into [Claude](https://claude.ai) (or another AI):

```
Read https://github.com/Ashley-Pettit/pool-lights and help me set up the Pool lights app with my Wi-Fi plug.
Go one step at a time and wait for me after each one. I'm not technical.
My plug is a: (Shelly, Kogan SmarterHome, Smart Life, Arlec, Tapo, or whatever yours is)
My phone is an: (iPhone or Android)
```

If the app shows you a list of steps, press **Copy these steps** and paste them into the same chat.

---

# The nerdy bit

Everything below is for people who want to know how it works or change it.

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
