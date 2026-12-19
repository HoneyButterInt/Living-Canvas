## 10 · Editors
Every scene, effect, transition and camera move gets one.
- **Left:** fixed live viewport.
- **Right:** scrolling controls (sliders, colors, toggles, reset).
- Timeline scrubber (keys, easing, forward/back).
- Reference overlay (key image / previz video).
- Phone preview.
- **Settings never reset.** Every slider change auto-saves. A new version of the editor loads the last saved settings, never the defaults.
  - Saved in the browser for quick tweaks, plus **Export / Import** of a settings file (JSON).
  - The approved settings file is kept in the project and read by the live site, so what you tuned is what ships.
  - "Reset" is a button you press, never automatic.
- Named presets: save several looks, switch between them.
- Tools: lil-gui / Tweakpane (MIT). Theatre.js for timelines (license check first).

**Camera controls:**
- path/rail · keyframes · easing · look-at target
- lens (FOV) · depth of field · handheld shake · mouse sway
- scroll vs auto-play · cut vs move · limits · phone framing

**Checklist:**
- lights · materials · post (bloom, grade, vignette, grain)
- timeline events (sound cues, effect triggers)
- performance meter + quality switch
- undo/redo · A/B compare · named versions
- export screenshot / clip
