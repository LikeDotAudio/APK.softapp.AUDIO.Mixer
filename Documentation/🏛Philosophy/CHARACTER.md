# Character — AUDIO.Mixer

## What it cares about
It cares about one home for the code. It is a tile, an address and a set of notes.

## Its voice
The description on the tile says what it is and is not:

> EVENT: AUDIO CONSOLE MIXER — a pointer: this tile opens AUDIO.Sampler, the home of the channel-strip mixer (it opens on #/mixer). Nothing is built in this repo.
> — `display.json:6`

The code that it opens speaks like this:

> so a tile opens the panel it is named for, not just the Sampler. The list is
> — `AUDIO.Sampler/libControl/App/oaDeepLink.js:19`

> An unknown or empty hash does nothing — the page opens as it always has.
> — `AUDIO.Sampler/libControl/App/oaDeepLink.js:22`

## Odd choices
- The repo name says "Mixer", but the desktop has a different Mixer window (`PODS/POD.THIN/OS/Mixer/`). This tile opens the pad mixer of the Sampler.
- The tile gives a portal address (`APK:...`), not a relative path into a sibling repository.

## Scars
- A placeholder page lived here until 2026-10-30. It said "Not built here yet" and carried its own copy of the palette. The architecture audit removed it.
- Copies of Sampler components once sat in `src/`. PLAN-3324.01 removed them, because a copy that nothing loads drifts.
