# Living Canvas: Creation Pipeline

**What:** interactive, cinematic scroll websites. A video game with no game.
**Owner:** Honey Brick. MIT license.
**Engine:** three.js (WebGPU, with a WebGL fallback). Unreal can't run a website.
**Companion:** [Image-to-3D-Guided-Pipeline.md](Image-to-3D-Guided-Pipeline.md)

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

---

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

---

## The stages
0. Purpose
1. Storyboard
2. Key image (8K)
3. Scene type + layers
4. Sky + background
5. Models
6. Textures
7. Place in world
8. Lighting + atmosphere
9. Effects
10. Camera
11. Transitions
12. Style keeping (LoRAs)
13. Sound
14. Site essentials

Plus: Editors, Animation, Performance budget.

---

## 0. Purpose (always first)
🟡 What is this for?

| Purpose | Priority | Load target | Loading screen | Fast lane |
|---|---|---|---|---|
| Portfolio | Work fast, wow second | < 2.5 s | Short or none | Yes, prominent |
| Studio / company site | Brand + clear info | < 2.5 s | Short, branded | Yes |
| Shop / sales | Speed + buying | < 2 s | None | Products up front |
| Landing page / campaign | One message, big wow | < 3 s | Short teaser OK | CTA always visible |
| Story / experience | Immersion | < 4 s | Yes, styled | Optional |
| Game | Play | Longer OK | Yes, with progress | Menu |
| Single image / hero piece | One stunning scene | < 2.5 s | None | n/a |

- Answer sets: how fast visitors reach the content, how heavy scenes can be, loading screen or not, how prominent the fast lane is.
- Also ask: who's the audience (recruiters, clients, fans)? Main action (contact, buy, play, browse)?

## 1. Storyboard
🟡 Which site/section? Feeling? Screen order? What does the viewer do?
- **Out:** one rough frame per screen + style + what moves + how it enters/leaves.
- Drafts made cheap on fal.

## 2. Key image (8K)
- Kling 4.0 image-to-image, 8K (our winner).
- Your images as reference. One take. Price first.
- You describe → I write the prompt → you approve.
- ✅ Approved image = locked bar.

## 3. Scene type + layers
🟡 Camera:
- **Still** → background + 2.5D layers, no skybox.
- **Drift** → parallax layers + some 3D.
- **Free / orbit** → 3D models + skybox.

🟡 Layers: backdrop/skybox · moving clouds · far parallax · mid parallax · animated far objects · foreground.
- First pass = **gray block** (plain shapes) to test camera and timing.

## 4. Sky + background
- **Still camera:** split the key image into layers; fill hidden areas.
- **Moving camera:** skybox (360° picture).
  1. Blockade Labs, key image as style ref. Horizon at eye level. Hero object left out.
  2. Export 8K picture + HDR (the HDR lights the scene).
  3. Cut into 6 faces: 4K desktop / 2K phone.
  4. Motion: cloud layer · parallax mountains · animated 3D pieces.
  5. Limit camera height so mountains don't slide.

## 5. Models
1. List models (you confirm).
2. Cut out each object.
3. 4 views: front, left, back, right.
4. Tripo multi-view (via fal, price first).
5. Blender cleanup: rebuild hard shapes; retopo organic.
6. UV unwrap.
- Blender open + MCP server started first.
- ✅ Overlay on key image. Shape must match.

## 6. Textures
- **Material sheet first:** material, color, shine, pattern size, aging. You approve.
- **Sources:** Poly Haven / ambientCG (free scans) · key image projected on · AI/hand for unseen sides.
- **Maps:** color · normal · roughness · AO · metal/glow if needed.
- **Two layers:** tiling (sharp up close) + baked aging.
- ✅ Side by side until approved.
- 🟡 **Re-texture?** 3–4 previews (metal, marble, glass, clay…). Material switch can even run live.

## 7. Place in world
- Real-world size.
- Grounded: contact shadow, water line, dust.
- Colors matched to the sky.
- ✅ Matched-camera frame vs key image.

## 8. Lighting + atmosphere
| Part | What | Cost |
|---|---|---|
| Sky light (HDR) | Soft light from the sky | Low |
| Key light | Main "sun" | Low |
| Shadows | Cast shadows | Medium |
| Baked light | Painted into textures | Free, can't change |
| Dynamic light | Reacts to hover/scroll | Medium |
| Fog / haze | Depth with distance | Low |
| Volumetrics | Visible light beams | High |
| Bloom | Glow on bright spots | Low–med |
| Color grade | Final mood filter | Low |
- Rule: bake what never changes.

## 9. Effects
- **Water:** keep (Gerstner, FFT, three.js Water/Water2). Tune per image.
- **Wind/particles:** three.quarks retired → WebGPU particles on flow fields (wind currents), with fallback.
- **Hover:** light follows cursor · objects lean/glow · ink spreads · paper folds · clay squishes.
- **Style signatures:**
  - Ink: bleeds in/out on scroll (black/blue)
  - Origami: folds/unfolds
  - Paper-mâché: peels/tears
  - Claymation: stop-motion steps
  - Neon: flicker, chase, glow

---

## Editors
Every scene, effect, transition and camera move gets one.
- **Left:** fixed live viewport.
- **Right:** scrolling controls (sliders, colors, toggles, reset).
- Timeline scrubber (keys, easing, forward/back).
- Reference overlay (key image / previz video).
- Phone preview.
- Save/load presets → the site reads them directly.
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

## Animation
AI video/image (Seedance, Kling video, Flux) = **flat only.** Use for previz or video on a card. Not for 3D motion.

| What | How | Where |
|---|---|---|
| Characters | Rig + motion clips | Mixamo (free), Tripo/Meshy auto-rig, AI mocap (Rokoko Vision, DeepMotion, Move AI) |
| Vehicles | Path + spinning wheels | Blender keys or code |
| Loops | Code/shader | In scene |
| Cloth, hair, crowds | Simulate + bake | Blender |
| Stop-motion look | Animate "on twos" | Timeline setting |

**Flow:** model → clean → rig → motion → GLB → timeline plays on scroll (reversible).

---

## 10. Camera
- Orbit · mouse drift · rails (path on scroll) · locked shots.
- 🟡 How far, high, close, fast? Scroll or mouse?
- Full resolution desktop; tuned down on phones only where needed.

## 11. Transitions
**Rule:** every transition plays backward too. Scroll = timeline.

1. **Storyboard:** you describe → 4–6 frames → 🟡 approve.
2. **Previz video (optional):**
   - fal → Seedance, **480p first**, then full res.
   - **ComfyUI** (free, local GPU): first frame + last frame → in-between clip.
     - Seedance in Comfy = paid partner nodes.
     - Wan (open model) = free, works with our LoRAs.
3. **Break down the video:**
   - key moments with timestamps
   - every effect per moment
   - map each effect to a live build
   - map moments to scroll ranges
   - sliders for every part
4. **Use the video as:**
   - **reference (recommended):** rebuilt live, sharp, interactive
   - the transition itself: fast, flat, heavy
   - hybrid: video for the flash, live 3D for the rooms
5. **Build live in three.js.**

**Portal example:**
- Spark ring opens in scene A.
- Next room visible **live** inside it (second camera, real depth).
- Scroll in: portal grows, surroundings parallax out, pass through.
- Crossing: rooms swap. Scroll back reverses.
- Sliders: speed, size, sparks, color, parallax, glow.

**Idea bank (never just a fade):**
- objects step aside / walk on
- pop down, rise back
- dive into the water
- objects sink, reveal behind
- light bloom wipe
- ink un-bleeds / bleeds in
- origami fold-up → unfold
- paper tear
- color drains to sketch → paints in
- time scrub the viewer can alter

## 12. Style keeping (LoRAs)
**LoRA** = small add-on that teaches an AI one look.
- Kling can't use LoRAs → LoRA model makes the style, Kling takes it to 8K.

**Make one:**
1. Collect 15–40 approved images.
2. Caption + trigger word (e.g. `myclay style`).
3. Train (fal or local). Price first.
4. Test with/without.
5. Save file + trigger word.

**When:** handmade looks · many screens · recurring characters.
**Maintenance:** style sheet per screen (LoRA, key image, materials, lights, sliders).

## 13. Sound
- **Starts muted.** Sound button always visible; choice remembered.
- 🟡 Sound or no sound?

| Layer | Example |
|---|---|
| Music | Per-scene score or evolving theme |
| Ambience | Wind, water, paper rustle |
| Scene sounds | Waterfall, windmill, cannon |
| Transition sounds | Whoosh, splash; **reverse on scroll back** |
| UI | Soft hover/click |

- Built on Web Audio + Howler.js / Tone.js (MIT).
- Crossfade with scroll. 3D sound where it fits. Small files per scene.
- **Mixer:** master · music · ambience · effects · transitions · UI · per scene · reverb/filter.
- **Sources:** your own · AI (e.g. ElevenLabs, license checked) · libraries (logged).

## 14. Site essentials
| Item | Why |
|---|---|
| Fast lane | Skip straight to the work |
| Real text underneath | Google + screen readers |
| Reduced motion | Setting + toggle; cuts/fades, no swoops |
| No flashing | Safety |
| Low-power mode | Weak devices |
| Fallback | Still image + text if no 3D |
| Loading screen | In the scene's style |
| Touch controls | Swipe + tap |
| Big-file hosting | Cloudflare R2, not the repo |
| Source backups | Art, models, audio versioned |
| AI usage rights | Check each model's terms |

**Navigation**
- Progress bar at top, a marker per scene.
- Tap a marker to jump.
- Menu: scenes + work / about / contact.
- Arrow keys + space. Back button works. Shareable link per scene.

**Phones**
- Portrait framing per scene.
- Swipe; tap replaces hover.
- Safe areas (notch, home bar).
- Big text and buttons.

**Heat + battery**
- Draw only when needed; pause when hidden or off-screen.
- 30 fps cap on phones.
- Lower internal resolution, sharpened.
- Auto quality steps down if fps drops.
- Battery saver → light version.
- Heavy effects off on phones.
- Test: 5 minutes on a real phone.

**Fast loading**
- Target: first scene **under 2.5 s** on a phone.
- Load scene 1 only; preload the next.
- Low-res first, then full.
- Compress: KTX2, Meshopt, AVIF/WebP, short audio.
- CDN + cache. Smaller files on phones.
- **Tests every check:** Lighthouse/PageSpeed · slow-4G test · size per scene · your phone.

**iPhone vs Android**
| Area | Rule |
|---|---|
| Sound unlock | Starts on first tap; mute shows real state |
| Built-in voices | Don't use; pre-made voice files |
| Voice input | Optional only; tap/scroll always works |
| Memory | Phone-sized textures; budget per scene |
| WebGPU | Always keep WebGL fallback |
| Low-power fps | Time-based animation |
| Fullscreen/vibrate | Never rely on them |
- Test on one iPhone + one Android every stage.

**Voice (optional)**
- 🟡 Voice or not?
- Narration: AI (ElevenLabs) or your voice, pre-rendered, through the mixer.
- Custom voice: cloned or designed; consent + license checked.
- Voice commands: extra only.
- Captions always.

**Localization**
- 🟡 Which languages? "English only" ends it.
- Text in translation files, never in art.
- Auto-detect + language switch.
- ElevenLabs: same voice across languages; native-speaker check.
- Captions per language. Only the chosen language loads.
- Room for longer text; RTL + fonts checked.
- Own web address per language (SEO).

---

## Performance budget
- Desktop + phone quality levels.
- Current scene only; next one preloads.
- Compressed textures and models.
- Bake lighting.
- Heavy effects at lower resolution.
- 60 fps desktop / 30+ phone.
- Phone test every stage.
- No flashing.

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

---

## Glossary
| Term | Meaning |
|---|---|
| three.js | Code library for 3D in the browser |
| WebGL / WebGPU | Browser graphics; old+universal / new+fast |
| Unreal | Game engine; not for websites |
| fal.ai | Pay-per-use AI models (our default) |
| Kling 4.0 | AI image model; our 8K winner |
| Seedance | AI video model |
| Wan | Free open video model |
| ComfyUI | Free local app for AI image/video; LoRAs; first/last frame |
| Flux / Qwen | Open image models that take LoRAs |
| Tripo / Hy3D | Image → 3D model |
| Blender | Free 3D software |
| MCP | Plug that lets an AI drive a tool |
| Blockade Labs | AI 360° skies |
| fSpy | Finds camera angle from a photo |
| Poly Haven / ambientCG | Free scanned materials |
| gltf-transform | Shrinks 3D files |
| ElevenLabs | AI voices, cloning, dubbing |
| Web Audio / Howler / Tone | Browser sound + helpers |
| Mixer | Volume sliders per sound type |
| Localization | Other languages |
| Mesh | The 3D shape |
| GLB / glTF | Web 3D file |
| Multi-view | 4 pictures → one 3D model |
| Retopology | Clean mesh over a lumpy one |
| Rig | Skeleton inside a model |
| Mixamo | Free auto-rig + moves |
| Mocap | Real movement → 3D character |
| Bevel | Tiny rounded edge |
| UV | Surface unfolded flat |
| Texel density | Pixels per meter |
| Bake | Save light/detail into a texture |
| Gray block | Plain-shape test version |
| PBR | Maps that react to real light |
| Base color / Normal / Roughness / AO | Color / bumps / shine / crevice shadow |
| ORM | AO + roughness + metal in one image |
| Tiling | Seamless repeat |
| Projection | Key image shone onto the model |
| KTX2 / Meshopt | Compression |
| Skybox | 360° sky picture |
| HDR | Image that holds real light |
| Parallax | Near moves faster than far |
| Volumetrics | Visible light in air |
| Bloom | Glow |
| Tone mapping | Bright light → screen color |
| LUT | Color filter file |
| Shader | GPU program that draws pixels |
| Particles | Many tiny sprites |
| Flow field | Invisible wind particles follow |
| LoRA | Add-on that teaches one style |
| Trigger word | Turns a LoRA on |
| Storyboard | Sketched frames of a shot |
| Scroll scrubbing | Scroll = timeline |
| Camera rail | Set path the camera flies |
| CDN | Servers near the visitor |
| Lighthouse | Google speed test |
| npm audit | Security scan for code |
| MIT | Free to use, keep the notice |
| SEO | Findable on Google |
| fps | Smoothness |
