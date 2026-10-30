# AUDIO.Mixer

> 🎵 **Audio Console Mixer** — Console — the Sampler's channel-strip mixer. This repo is a **placeholder page**: it registers the app in
> the APK.audio menu and draws an empty viewport. The working code lives once, in `AUDIO.Sampler`.

---

## 🧩 Architectural Role
* **Family**: AUDIO softapp (stub) — `PODS/POD.THIN/Softapps/AUDIO/`
* **Category**: Mixing console
* **Pipeline Stage**: `01` — from `subGroup` `"01 · Event"` (`OS/system/project-apps.json`).

---

## ⚙️ Repository Overview
This repository is a standalone git repo, registered as a submodule of the APK.audio monorepo at
`PODS/POD.THIN/Softapps/AUDIO/AUDIO.Mixer`. It holds three things:

* `index.html` — `Mixer.Like.Audio — Audio Console Mixer`: a header and an empty `#app-viewport`. No script, no network, no MQTT.
* `display.json` — how the app files itself in the menu (`id` `AudioMixer`, group `Pipeline`,
  subGroup `01 · Event`).
* `Documentation/` — these notes.

There is nothing to build, no config file, no port and no test suite in this repo.

---

## 🚀 Usage & Integration
* **Web Portal Entry**: `/repo/PODS/POD.THIN/Softapps/AUDIO/AUDIO.Mixer/index.html` — the URL the OsApi's
  project walker gives it in `OS/system/project-apps.json`, under the name *Audio Console Mixer*.
* **Run it**: open `index.html` in a browser, or through the portal entry above. It draws the header only.
* **Remote Repository**: `https://github.com/LikeDotAudio/APK.softapp.AUDIO.Mixer.git`

## 📦 Where the code is

The mixing console itself is `AUDIO.Sampler/libControl/Mixer/`, compiled into `AUDIO.Sampler/dist/app.js` by
`AUDIO.Sampler/build.mjs` from the file lists in `sources.json`:

* `Mixer.jsx` — one strip per pad: volume, pan, mute, solo, master and click level
* `SvgFader.jsx, SvgKnob.jsx, GalaxyKnob.jsx` — the fader and knob widgets
* `SamplerEditor.jsx` — the per-pad sample editor the mixer opens

The shell's own **Mixer** display is a different thing: `PODS/POD.THIN/OS/Mixer/` (one fader per deliverable, four VCAs), not this stub and not the Sampler's mixer.

Tests for that code live in `AUDIO.Sampler/test/` and run with `npm test` (or `node test/<name>.test.mjs`)
from `AUDIO.Sampler/`. Checked 2026-10-30:

* No test names `Mixer.jsx`. `test/console-surface.test.mjs` (12 cases, 12 pass) covers `GalaxyKnob`; `test/harness.mjs` loads `SvgFader`.

The 5 file(s) that used to sit in `src/` were copies of the Sampler's own components. They were removed by PLAN-3324.01
(2026-09-26), because a copy that nothing loads drifts, and a grep then reads it as live.

---

## 🏛 Philosophy

What this repo actually does, and where:

1. **One source, no copies.** `index.html` loads nothing; the component exists once, in
   `AUDIO.Sampler/libControl/Mixer/`. A copy that nothing loads drifts and then reads as live to a grep —
   the reason given by PLAN-3324.01 when the copies here were deleted.
2. **A folder declares itself.** `display.json` sits beside `index.html`, and that is the whole
   registration: `WEB.OsApi/SRC/server.py` (`walk_project()` → `place_app()`) finds `index.html`,
   takes `name`, `icon` and `description` from the manifest, and files the stage from `subGroup`.
   No code in the OS changes to add or remove this app.
3. **A placeholder says it is a placeholder.** The page draws a title and an empty viewport and
   claims nothing on the bus — no topic is published, no port is opened (`index.html`).
4. **Colour comes from the theme accent, not a fixed palette.** The strip colours are tints and shades of `var(--accent)`, so a theme change recolours the rack. Where: the `PALETTE` constant in `AUDIO.Sampler/libControl/Mixer/Mixer.jsx`. A property of the Sampler's code, not of this repo.

Where the doctrine in `Documentation/🏛Philosophy/Soft Apps/` says otherwise, the code above is what
runs; the differences are listed in `Documentation/🔍Audits/KNOWN_ISSUES.md`.

## 📚 Documentation
The wiki: [`Documentation/README.md`](Documentation/README.md) — principles, architecture, delivery, audits.

<!-- wiki:smoke -->
**Smoke test** — ❌ FAIL 1/2 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
