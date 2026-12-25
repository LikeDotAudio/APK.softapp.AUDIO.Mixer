# Development ideas — AUDIO.Mixer

These are directions that the code shows. They are not a plan. Plans live only in the root `roadmap.htm`.

- **A pointer is reversible.** Add an `index.html` here and point `app` at it. Then the feature has its own page. The README says why it has none now: the Sampler builds one bundle and its tests gate that bundle.
- **The deep link is the module boundary.** `OA_DEEP_LINKS` gives each tile a stable name for a view. No panel learns about URLs, because the link code only sends events.
- **The feature itself.** The strip buttons show that each channel effect is a faceplate the mixer can open. The deep link table lists one view name for each of those effects.
- **Source of the feature.** `AUDIO.Sampler/libControl/Mixer/`: `Mixer.jsx`, `SvgFader.jsx`, `SvgKnob.jsx`, `GalaxyKnob.jsx`, `SamplerEditor.jsx`.
