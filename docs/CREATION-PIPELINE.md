# Living Canvas: Creation Pipeline

**What:** interactive, cinematic scroll websites. A video game with no game.
**Owner:** Honey Brick. MIT license.
**Engine:** three.js (WebGPU, with a WebGL fallback). Unreal can't run a website.
**Companion:** [Image-to-3D-Guided-Pipeline.md](Image-to-3D-Guided-Pipeline.md)

---

**How to read this:** this is the index. Read it, then open **only** the stage files the project uses (listed in its `STATE.md`). Skipped stages cost nothing.

---

## How we work
- I teach → you decide → I build.
- 🟡 **GATE** = I ask, one thing at a time.
- ✅ **CHECK** = compare against the approved key image. **The image is the bar.** No match → go back and fix.
- Brainstorm first: 3–5 ideas per stage. "I don't know" = I pitch.

## Standing rules
- **Skip anything:** one answer ("no sound") ends a stage.
- **Add sections any time:** each runs through the same stages.
- **Editors for everything** (see Editors).
- **fal.ai first** for all AI generation. Anything else: reason + price + your OK.
- **Price first.** One take. No extra runs.
- **Paid tools:** one-time purchase only. List price, where to buy, license, why.
- **Check for newer tech** at every check.
- **License check** on every tool and asset.
- **Safety check** on every tool:
  - official source, actively maintained
  - security scan; no hidden downloads or phone-home code
  - no cracked or "free premium" versions
  - reputation checked
  - libraries hosted on our own site

## Any idea works
Examples: a floating castle firing cannons into smoke clouds; flying through clouds.
1. Describe it.
2. I pitch 3–5 ways and pick a build type per part.
3. Storyboard → stages.

## Build types
| Type | What | Light | Example |
|---|---|---|---|
| Flat painting (2.5D) | Layers printed into one still sheet | Painted | Ink forest |
| Diorama cards (2.5D) | Thin cards at depths | Real, with shadows | Paper trees, origami |
| Parallax layers | Images sliding at different speeds | Painted | Ring, desert |
| Full 3D | Models seen from any side | Full PBR | Tower, castle |
| Volume / particles | Smoke, clouds, mist, sparks | Glow | Cannon smoke |
| Shader surface | Drawn by code | Varies | Water, neon, ink bleed |

**Pick:** turns around → full 3D. Painted → flat painting. Craft → diorama. Air → particles.

## Scene library
| Scene | Style | Build |
|---|---|---|
| Ocean | Photoreal | Shader water + skybox |
| Floating cloud | Surreal | 3D island + clouds + water |
| Neon frame | Neon | Glow shader + bloom |
| Ink forest | Ink wash | Flat painting |
| Paper | Paper craft | Diorama cards |
| Tower | Brutalist storm | Full 3D + skybox + mirror water |
| Ring | Cosmic | Parallax + particles + aurora + water |
| Origami | Origami | Diorama + water/waterfalls |
| Desert | Game art (back burner) | Parallax + particles |

## Stage files
| File | Stage | When needed |
|---|---|---|
| [00-purpose.md](stages/00-purpose.md) | Purpose | always |
| [01-storyboard.md](stages/01-storyboard.md) | Storyboard | always |
| [02-key-image.md](stages/02-key-image.md) | Key image (8K) | always |
| [03-scene-type.md](stages/03-scene-type.md) | Scene type + layers | always |
| [04-sky.md](stages/04-sky.md) | Sky + background | moving camera |
| [05-models.md](stages/05-models.md) | Models | 3D objects |
| [06-textures.md](stages/06-textures.md) | Textures | 3D objects |
| [07-place-in-world.md](stages/07-place-in-world.md) | Place in world | 3D objects |
| [08-lighting.md](stages/08-lighting.md) | Lighting + atmosphere | 3D / lit scenes |
| [09-effects.md](stages/09-effects.md) | Effects | water, particles, hover |
| [10-editors.md](stages/10-editors.md) | Editors | always |
| [11-animation.md](stages/11-animation.md) | Animation | characters, vehicles, creatures |
| [12-camera.md](stages/12-camera.md) | Camera | moving camera |
| [13-transitions.md](stages/13-transitions.md) | Transitions | more than one screen |
| [14-style-loras.md](stages/14-style-loras.md) | Style keeping (LoRAs) | many screens / one style |
| [15-sound.md](stages/15-sound.md) | Sound | if sound |
| [16-site-essentials.md](stages/16-site-essentials.md) | Site essentials | always |
| [17-voice.md](stages/17-voice.md) | Voice | if voice |
| [18-localization.md](stages/18-localization.md) | Localization | if other languages |
| [19-performance.md](stages/19-performance.md) | Performance budget | always |
| [20-glossary.md](stages/20-glossary.md) | Glossary | when a term is unclear |

## Verify before relying on it
- newer options at every check
- best free WebGPU particles
- three.js MCP?
- Seedance version + price; best free local video model
- best LoRA trainer per style
- current iPhone/Android browser limits

## Start
1. Pick site + screen.
2. Storyboard.
3. One gate at a time.
