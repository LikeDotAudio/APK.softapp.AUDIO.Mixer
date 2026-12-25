# Audio Console Mixer — user manual

## Purpose
This tile opens the channel-strip mixer of AUDIO.Sampler. The repository holds only the tile. The program is in AUDIO.Sampler.

## Before you start
- Use a browser with Web Audio.
- Get the APK.audio portal or the published site that serves AUDIO.Sampler.
- Web MIDI permission is optional. The pads play by click and touch without it.

## Install and start
You install nothing for this tile. The Launch Pad reads `display.json` and shows the tile.

To open the view without the Launch Pad, open this address on the portal:

```
/APK:Softapps/AUDIO/AUDIO.Sampler/index.html#/mixer
```

## How to operate
1. Click the tile `Audio Console Mixer` on the Launch Pad.
2. Move a fader to set the level of a pad.
3. Click `S` to hear one pad alone.
4. Turn the pan knob to move the pad left or right.
5. Click `GATE`, `EQ`, `COMPRESS` or `DRIVE` to open the faceplate for that pad.

## The screen
![Audio Console Mixer: the page that this tile opens (AUDIO.Sampler at #/mixer)](../%F0%9F%93%B8Shots/AUDIO.Mixer-mixer.png)

- One strip for each pad. The demo kit has 16 pads.
- Each strip has a name, a solo button (`S`), a level fader and a meter.
- Buttons below the fader open `SYNTH`, `SAMPLER`, `DRIVE`, `GATE`, `EQ` and `COMPRESS`.
- A pan knob and the effect send knobs are at the bottom of each strip.

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| A message says the browser blocked MIDI | Web MIDI permission is not given | Allow MIDI and click `Retry`, or click `Dismiss` |
| The Sampler opens but the view does not change | The browser holds an old bundle, or the hash has a wrong name | Reload the page and check the hash `#/mixer` |
| The tile is not on the Launch Pad | The application list is old | Run `build_os_manifests.py` |
| No sound | The browser has not started audio | Click in the page once |

## Limits
- This repository has no page, no program and no settings of its own.
- The tile works only where the server also serves AUDIO.Sampler.
- The screenshot shows the demo kit with no broker connected.
