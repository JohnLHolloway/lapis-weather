# Weather for Lapis

I wanted something I could leave on the desk and glance over at. When it’s foggy, I get the lake. When it snows, I get the pines. The screen has 400 × 240 pixels and each one is either black or white. The gray in the clouds is a pattern of dots.

![Nine seconds of the lake scene](screenshots/weather-loop.gif)

[The original project notes](https://www.johnholloway.us/posts/lapis-2-what-i-plugged-in.html#section-3) · [Controls](#controls) · [Screen protocol](#screen-protocol)

## Quick start

On Lapis, use the `lapis` account. The renderer needs NumPy in the workspace Python 3.13 environment and the device’s own fonts. The live window also needs PyGObject (Gio), the display daemon and membership in `lapis-display-client`.

```sh
git clone https://github.com/JohnLHolloway/lapis-weather.git
cd lapis-weather
./run.sh --preview png --out /tmp/weather.png --scale 2
```

That writes one offline frame without opening a window. Use `--out` for the filename. The preview still needs the device fonts.

**Before going live:** By default the app asks ipwho.is for an approximate location and saves a successful lookup to `config.json`. To skip that lookup, copy [config.example.json](config.example.json) to `config.json`, set `latitude` and `longitude`, and replace `home` with a nonempty place name. Choose `imperial` or `metric`. Live forecasts send the coordinates to Open-Meteo.

Run `./run.sh` in the foreground or start on a particular view with `./run.sh --vista ridge`. For a managed session, replace `<id>` with the session ID:

    lapis background run --session-id <id> --description "Weather" -- sh ./run.sh

## What it does

**The sky follows the sun.** Solar altitude and azimuth are computed on-device
with NOAA's low-precision formulas, so dawn, midday, dusk and night drift by
themselves. The moon rides the same path, lagged by its phase, and is drawn as an
actual crescent or gibbous from the synodic month.

**The weather changes the picture.** Live conditions come from
[Open-Meteo](https://open-meteo.com) (no API key required): cloud
cover thins or thickens the sky, rain falls as slanted dashes that flip polarity
over dark and light ground, snow falls as single pixels, fog sits on the water,
and cold precipitation turns to snow whatever the icon says.

**The weather also chooses the view.** Snow brings you to the pines, fog to the
lake, thunder to the ridge, a clear night to the high ground, a low sky and wind
to the shore, a bright open day to the meadow.

The app fetches weather every 15 minutes and keeps the last good reading if a request fails. In between, it checks the scene once a minute. It waits for the same choice twice and for more than 150 seconds in the current scene before switching. A fresh forecast can change the view sooner. Picking a view by hand doesn’t lock it for 20 minutes as described in the original post.

**One-bit illustration.** Mountains and clouds get one-pixel contours so shapes
read at a glance; gradients become ordered dither with a little fixed grain; type
is stamped after the dither with a one-pixel halo. The clock and captions live on
a solid ink footer, so text never fights the landscape.

**Small details.** Snow settles on the ground and freezes the lake. A lighthouse
on the shore sweeps its beam after dark. A cabin window lights at night. Birds
cross now and then; the moon leaves a broken path on the water.

## Screenshots

| | |
|---|---|
| ![dawn fog](screenshots/stillpoint-dawn-fog.png) | ![noon lake](screenshots/stillpoint-noon-lake.png) |
| dawn, fog in the trees | noon, a few clouds |
| ![dusk ridge](screenshots/stillpoint-dusk-ridge.png) | ![night meadow](screenshots/stillpoint-night-meadow.png) |
| dusk, under a low sky | night, clear over the meadow |

## Controls

| | |
|---|---|
| **A** | next view |
| swipe left / right | previous / next view |
| tap the fingerprint sensor | hide the words, just the scenery |
| swipe up / down | a small card of details |
| **B** | back to the system |

## Screen protocol

The app passes one end of a `SOCK_SEQPACKET` pair to `lapis-hwserviced` over D-Bus. It waits for a frame request, then sends a 56-byte LPFW header followed by 12,000 bytes of pixels. The daemon reports whether it presented or dropped the frame.

See [the protocol notes and Python example](https://github.com/JohnLHolloway/lapis-app-window-notes) or read `/usr/share/lapis-hwserviced/app-window/protocol-v1.json` on the device.

## Layout

| file | role |
|---|---|
| weather.py | D-Bus window, wire protocol, input, weather-driven view choice |
| render.py | the painting: sky, ridges, trees, water, weather, type |
| fonts.py | reads the device's BMFont .fnt + .mono atlases |
| data.py | Open-Meteo, solar and lunar geometry, battery, config |
| preview.py | render a single frame to PNG without a display |
| make_previews.py | the stills and the looping GIF in screenshots/ |
| review.py | blur a one-bit frame into the grey a human actually perceives |
| cleanup.py | dev helper: stop stray instances |

## License

[MIT](LICENSE). The app reads the device’s font files at runtime. They aren’t included here.
