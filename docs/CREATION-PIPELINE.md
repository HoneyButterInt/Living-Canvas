# Living Canvas: Creation Pipeline

**What we're making:** a video game with no game. Each screen is a stunning, interactive scene with its own art style (ink, origami, paper-mâché, claymation…). You scroll through it like an interactive film, forward **and backward**.

**Owner:** Honey Brick. Living Canvas is a Honey Brick pipeline.

**Used for:** portfolio, artist and studio websites.

**Engine:** three.js in the browser. Unreal can't run a website (only expensive cloud streaming). Unreal stays for game and trailer work.

**How we work:**
- I teach, you decide, I build.
- At every 🟡 **GATE** I ask you questions, one decision at a time.
- At every ✅ **CHECK** the work is compared to the approved image. **The image is the quality bar, period.** If it doesn't match, we go back and fix it.

**Who works on it:** the creative directors make the calls at every gate; the AI assistant teaches, brainstorms and builds.

**Brainstorm at every stage:** each stage starts with ideas before building. You say what you want, or say "I don't know", and I pitch 3–5 options (with quick sketches where it helps). We pick one and only then build. This goes for stories, layers, materials, lighting, effects, camera and transitions alike.

## Standing rules (apply to everything)

- **Every stage can be skipped.** Each gate allows a one-line answer like "no sound", and that stage is done.
- **Add sections any time.** A new section, screen or idea can be added at any point. It branches off and runs through the same stages and gates.
- **Ideas both ways.** I recommend what a layperson needs, and you can ask "what do you recommend?" at any gate.
- **Everything gets an editor.** Every effect, light, sound and camera move gets sliders and color pickers (like the water lab), so it can be tuned without code.
- **Always check for newer tech.** At every check I look for anything new and better (water, particles, lighting, audio, AI models) before locking a choice.
- **License check, always.** Every tool and asset gets checked: free for commercial use? Credit required?
- **fal.ai first.** For any AI generation (images, video, 3D, voice/audio, LoRA training, upscaling), use fal.ai by default. Use another service only if fal doesn't offer what's needed, or something else is clearly better; then say which, why and the price, and ask first.
- **Paid tools are allowed** if they're a one-time purchase (no subscription). Each one is listed with **price, where to buy it, license and why**.
- **Safety check, always.** Before using any tool, library, plugin or asset:
  - official source only (the maker's site, GitHub or npm), and it's actively maintained
  - a check for known security problems (npm audit) and for hidden code that phones home, injects scripts or downloads things
  - no cracked or "free premium" versions, ever
  - reviews and reputation checked, so no scams
  - libraries kept on our own site, not pulled live from strangers' servers

**New to a term?** See the **Glossary** at the bottom.

**Companion file:** [`Image-to-3D-Guided-Pipeline.md`](Image-to-3D-Guided-Pipeline.md) covers the detailed model-building steps (Tripo, Blender, textures).

---

## This is for ANY idea, not just the examples

The ink and the tower are only examples. The pipeline works for **every** scene we liked, and for any new idea from the team. For example:
- a floating castle where each room fires a cannon and you fly into the smoke cloud
- flying through clouds

**How a brand-new idea gets handled:**
1. **Describe it** in your own words. No idea is too weird.
2. **I brainstorm 3–5 ways** to pull it off, and pick a **build type** for each part (see below).
3. **Storyboard it**, then go down the stages.

## Build types: how each part gets made

Every scene mixes these. Each part gets one type.

| Build type | What it is | Light | Example |
|---|---|---|---|
| **Flat painting (2.5D, paper locked)** | Flat layers at different depths, all **printed into one still sheet of paper**. The camera never moves, but the drawing moves as if it did. | Painted on, no real light | Ink forest: ink sucks out of the paper as new ink bleeds in |
| **Diorama cards (2.5D, lit)** | Real thin cards standing at different depths, like a paper theater | **Real light**: cards cast shadows on the cards behind, with edge thickness and paper fiber | Paper trees, paper-mâché, origami layers |
| **Parallax layers** | Image layers sliding at different speeds | Mostly painted | Ring, desert, background mountains |
| **Full 3D** | Real models you can see from any side | Full PBR light | Tower, floating castle |
| **Volume / particles** | Things made of air: smoke, clouds, mist, dust, sparks | Glows, scatters light | Cannon smoke, flying through clouds |
| **Shader surface** | A surface drawn by code | Depends on the look | Water, neon glow, ink bleed |

**Rule of thumb:**
- Does it need to turn around? Then it's **full 3D**.
- Does it need to look painted? Then it's a **flat painting**.
- Does it need to look like a physical craft? Then it's **diorama cards**.
- Is it made of air? Then it's **volume / particles**.

## Scene library: everything we liked (all in play)

| Scene | Style | Main build types |
|---|---|---|
| #1 Ocean | Photoreal sea | Shader water + skybox |
| #2 Floating cloud | Surreal | Full 3D island + volume clouds + shader water |
| #2 Neon frame | Neon | Shader glow + bloom |
| #3 Ink forest | Ink wash | Flat painting (paper locked) |
| #3 Paper | Paper craft | Diorama cards |
| #5 Tower | Brutalist / storm | Full 3D + skybox + mirror water |
| #6 Ring | Cosmic | Parallax + particles + aurora + water |
| #8 Origami | Origami | Diorama cards + shader water/waterfalls |
| #10 Desert | Game art (back burner) | Parallax + particles (new system) |

New ideas get added here as they're approved.

---

## The stages

1. Story and storyboard
2. Key image (8K)
3. Scene type and layer plan
4. Sky and background
5. Models
6. Textures and re-texturing
7. Place it in the world
8. Lighting and atmosphere
9. Effects (liquid, particles, hover)
10. Camera
11. Transitions (forward and backward)
12. Style keeping (LoRAs) and maintenance
13. Sound and music
14. Site essentials (fast lane, navigation, phones, heat and battery, fast loading, iPhone vs Android, voice, localization, accessibility, SEO)

Plus the **performance budget**, which applies to every stage.

---

## Stage 1: Story and storyboard

The site is a story, so we plan it like a film.

🟡 **GATE 1:**
- Which site, and which section?
- What's the feeling or the message of each screen?
- What's the order of the screens? (This is the story.)
- What does the viewer **do** on each one: look, hover, drag, scroll?

**Out:** a storyboard. For each screen: one rough frame, its art style, what moves, and how it leaves and enters (see Stage 11).

**Tool:** I draft the boards as quick images (fal, cheap models) for you to approve before any expensive rendering.

---

## Stage 2: Key image (8K)

- **Tool:** Kling 4.0 image-to-image at 8K. It won our tests.
- **Rules:**
  - Always use your images as references unless you say otherwise.
  - One take at a time. No extra runs without asking.
  - I tell you the price first.
- **Prompts:** you describe it in your words, and I write the full prompt and show it to you before running. If a prompt falls short, I rewrite it, not you.

✅ **CHECK:** you approve the image. It becomes the locked quality bar for this screen.

---

## Stage 3: Scene type and layer plan

🟡 **GATE 3: How does the camera move?**

| Camera | What we build |
|---|---|
| **Stays still** (an animated painting) | Background plus 2D/2.5D layers. No skybox. Effects must blend **into** the art. |
| **Small drift or tilt** | Layers at different depths (parallax), plus a few 3D pieces |
| **Moves freely or orbits** | Real 3D models plus a skybox |

🟡 **GATE 3B: How many layers?** More layers look richer but cost more to build and to run.

| Layer | When we need it |
|---|---|
| Static backdrop / skybox | Always (the base) |
| Moving cloud layer | Clouds drift across the sky |
| Far parallax (mountains) | The camera moves, so distant things shift slowly |
| Mid parallax | More depth |
| Animated far objects | Mountains that crumble, things in the distance that move |
| Foreground | Frames the shot and adds depth |

**First pass: the gray block.** I build the scene with plain shapes in three.js first, so we can feel the camera, layers and timing before any art goes in. Cheap to change.

---

## Stage 4: Sky and background

### If the camera stays still: a background
- Made from the key image: split into layers, with hidden areas filled in so nothing tears when layers shift.

### If the camera moves: a skybox
A skybox is a 360° picture wrapped around the scene, so wherever you look there's sky.

**How we make it (I walk you through it):**
1. **Make it:** Blockade Labs Skybox AI with the key image as the style reference. Horizon at eye level, and the hero object left out.
2. **Export:** the 8K picture (the look) plus the HDR (the light, which lights the scene).
3. **Sharpen:** I cut it into 6 cube faces (4K desktop / 2K phone).
4. **Make it move (if wanted):**
   - **Moving clouds:** a separate cloud layer (a dome or flat cards) drifting slowly over the still sky.
   - **Parallax mountains:** separate cut-out layers or simple 3D shapes in front of the sky.
   - **Crumbling or animated distant things:** real 3D pieces that we animate.
5. **Camera limit:** the camera stays within the height the sky was made for, or distant things slide unnaturally.

---

## Stage 5: Models

The full step-by-step is in [`Image-to-3D-Guided-Pipeline.md`](Image-to-3D-Guided-Pipeline.md). Short version:

1. List every model the scene needs (you confirm).
2. Cut each object out at the highest resolution.
3. Make 4 matching views: front, left, back, right.
4. Tripo multi-view to 3D (I run it through fal, price first).
5. Blender cleanup: rebuild clean for hard shapes, retopology (a clean mesh traced over the top) for organic shapes.
6. UV unwrap (the surface laid flat so textures wrap on).

**Blender connection:** before this stage, open Blender on the desktop and start the MCP server in its panel, so I can work in it directly.

✅ **CHECK:** the model overlaid on the key image from the matched camera. Shape must match.

---

## Stage 6: Textures and re-texturing

### Getting it to match
- **Material sheet first:** for each surface I write down what it's made of, its color, how shiny it is, its pattern size and its aging. You approve.
- **Sources:**
  - Free scanned PBR (Poly Haven / ambientCG) for real detail
  - The key image projected onto the model for an exact match from the main angle
  - AI or hand work for the sides the image never showed
- **Maps:**
  - **Base color:** the color itself
  - **Normal:** small bumps
  - **Roughness:** matte vs shiny
  - **AO:** shadow in the cracks
  - **Metallic** and **Emissive** (glow), only if needed
- **Two layers:** a repeating material for up-close sharpness, plus a unique baked layer for aging.

✅ **CHECK:** side by side with the key image until you approve.

### Re-texturing (only if you want it)
🟡 **GATE 6: Keep it, or try another material?**
- I show you **3–4 quick previews** of the same model in other materials (metal, marble, glass, clay, gold…).
- You pick one, and I swap the material set and re-tune it against the lighting.
- Because the textures are PBR (built to react to real light), a new material looks right in the same scene with no relighting.
- The model keeps a **material switch**, so we can even swap materials live on the site (for example, on hover or on scroll).

---

## Stage 7: Place it in the world

- The models go into the scene at real-world size.
- They're grounded: contact shadows, a water line, or dust where they touch the ground.
- They're checked against the sky so their colors sit in the same light.

✅ **CHECK:** the matched-camera frame next to the key image.

---

## Stage 8: Lighting and atmosphere

Lighting decides whether it looks like a game cinematic or a cheap demo. I curate it and explain each part.

| Part | What it is (plain English) | Cost on the page |
|---|---|---|
| **Sky light (HDR)** | The sky picture lights everything softly | Low |
| **Key light** | The main "sun" from one direction | Low |
| **Shadows** | Dark shapes objects cast | Medium. Kept small and soft |
| **Baked light** | Lighting painted into the textures ahead of time | Free at runtime, but can't change |
| **Dynamic light** | Light that changes live (hover, scroll, time of day) | Medium |
| **Fog / haze** | Air getting thicker with distance | Low |
| **Air density (volumetric)** | Light you can *see* in the air: god rays, glowing mist | High. Used sparingly, at lower resolution |
| **Bloom** | A glow around bright spots | Low–medium |
| **Color grade** | A final color filter to match the mood | Low |

**Rule:** bake what never changes, and make dynamic only what the viewer interacts with.

---

## Stage 9: Effects

### Liquid (keep)
The current water setups (Gerstner, FFT ocean, three.js Water / Water2) are good. Each screen gets tuned to its key image (for example, mirror-calm means the ripple map is off).

### Wind / particles (replace)
The three.quarks desert wind failed. **Retired.** The new direction:
- **WebGPU** (the newer, faster graphics system in browsers) with three.js's built-in GPU particle tools, so the graphics card moves hundreds of thousands of particles instead of the processor.
- Particles that follow **flow fields** (invisible wind currents), so sand, dust, snow, leaves and sparks swirl naturally instead of drifting in lines.
- A fallback to the older system on devices without WebGPU.
- I'll research and test the current best free options before building. Every effect gets sliders.

### Hover and interaction
Every screen gets interaction that fits its style:
- Light reacting to the cursor
- Objects leaning, glowing or swapping material
- Ink spreading under the mouse
- Paper folding up
- Clay squishing

### Style-specific effects
| Style | Signature effect |
|---|---|
| Ink | Bleeds in and un-bleeds as you scroll, in a color you pick (black / blue) |
| Origami | Folds and unfolds into place |
| Paper-mâché | Layers peel and tear away |
| Claymation | Stepped, choppy "stop-motion" movement (on purpose) |
| Neon | Flicker, chase lights, glow |

---

## Stage 10: Camera

- I build the camera controls. You never touch code.
- **Options:**
  - Orbit
  - Drift with the mouse
  - **Rails** (the camera flies a set path as you scroll)
  - Locked shots
- 🟡 **GATE 10:** how far, how high, how close, and how fast? Does scroll drive the camera, or does the mouse?
- **Sharpness:** full resolution on desktop, tuned down on phones only where needed.

---

## Stage 11: Transitions (forward AND backward)

**The key rule:** it's a website, so people scroll back. **Every transition must play in reverse too.** Scroll position = a spot on the timeline, like scrubbing a video.

### Step 11.1: Storyboard the transition
- You describe it in your words. I turn it into a 4–6 frame storyboard.
- 🟡 **GATE 11:** you approve the storyboard.

### Step 11.2: Preview it as a video (optional, for planning)
- **Tool:** fal, using **Seedance** (the best quality we know of).
- **Cheap first:**
  - Render at **480p** first.
  - Upscale or re-render at full resolution only after you approve.
- **Free or cheap option:** open video models (such as Wan) can run on a local RTX GPU at no cost per render. Worth a test.
- **Prompts:** I write them from the storyboard and show you before running. Price first, one take at a time.

### Step 11.3: Build it live in three.js
The preview video is the target. The real transition is built **live from the scene's own objects**, so it's sharp and reversible.

**Idea bank (never just a fade):**
- Objects **step aside** or animate offstage; the next scene's objects walk on.
- Things **pop down** below the frame as you scroll, then rise back up when you scroll back.
- **Dive into the water:** the camera plunges under the surface and comes up in the next world.
- Objects **sink into the water**, revealing what's behind them.
- **Light blooms outward** from a point and wipes into the next scene.
- **Ink un-bleeds** off the page while the next image bleeds in.
- **Origami folds up** into a shape that unfolds as the next screen.
- **Paper tears** away to reveal the layer beneath.
- **Desaturate to sketch:** color drains to linework, then the new scene paints in.
- **Time scrub:** the scene rewinds or fast-forwards, and the viewer can **alter** it (the "weird game" idea).

---

## Stage 12: Style keeping (LoRAs) and maintenance

### What a LoRA is
A LoRA is a small add-on trained on your images that teaches an AI model **one specific look** (your claymation, your origami). Every new image then comes out in that same style, so the site stays consistent across screens and updates.

### Honest note
Kling (our 8K winner) **can't use LoRAs**. LoRAs work on open models (Flux, Qwen, Wan for video). So the flow is:
1. The LoRA model makes the image in **your exact style**.
2. If needed, Kling takes it as a reference to push it to 8K.

### How we make one (I teach you)
1. **Collect:** 15–40 approved images of one style (from our Kling runs).
2. **Caption:** I write a short description for each, plus a trigger word (for example, `myclay style`).
3. **Train:** a LoRA trainer on fal (or locally on your own GPU). I show you the price first.
4. **Test:** the same prompt with and without the LoRA, compared side by side.
5. **Save:** the LoRA file plus its trigger word, logged in the project.

### When we need one
- Claymation and other handmade looks, where consistency matters most
- Any style that will need many screens or future updates
- Recurring characters or objects

### Maintenance
- Each site has a **style sheet** per screen: its LoRA, key image, materials, lighting settings and effect slider values.
- A new screen in an existing style starts from that sheet, so nothing drifts.

---

## Stage 13: Sound and music

### Mute comes first
- The site **starts muted**. Most people don't want surprise audio, and browsers block it anyway.
- A clear sound on/off button is **always visible**, and the choice is remembered on the next visit.
- An optional "sound on for the full experience" hint on the first screen.

🟡 **GATE 13:** sound or no sound? "No sound" ends this stage.

### What gets sound (I walk you through each one)
| Layer | What it is |
|---|---|
| **Music** | A score per scene or one theme that changes with each scene |
| **Ambience** | The world's background sound: wind, water, paper rustle, city hum |
| **Scene sounds** | Things in the scene: a waterfall, a windmill creak, a cannon boom |
| **Transition sounds** | Whooshes, ink swells, paper tears, a splash for the dive, and they **play backward when you scroll back** |
| **UI sounds** | Soft hover and click sounds |

### How it's built
- **Web Audio** (built into every browser, free) as the engine, with **Howler.js** or **Tone.js** (both free, MIT license) on top where they help.
- Sound tied to scroll: music crossfades between scenes, and ambience gets louder or quieter as you move.
- **3D sound** where it fits: a waterfall sounds louder when the camera is near it.
- Small files, loaded per scene, so the page stays fast.

### The mixer
A built-in mixer with sliders for:
- master, music, ambience, effects, transitions and UI levels
- per-scene levels and crossfade speed
- simple reverb and filter (for example, muffled when you dive underwater)

The settings are saved per scene, so they stay put.

### Where the sounds come from
- **Your own sound design and music** (best, since it's your craft)
- **AI sound and music** (for example, ElevenLabs), with the license checked for commercial use
- **Libraries**, always license-checked, with the source logged for each sound

---

## Stage 14: Site essentials

These make it a real website, not just a demo.

| Item | Why |
|---|---|
| **Fast lane** | A skip button or plain menu straight to the work, for recruiters and clients in a hurry |
| **Real text underneath** | Readable HTML text, so Google and screen readers can read the site (SEO) |
| **Reduced-motion mode** | Respects the visitor's "reduce motion" setting, plus an on-site toggle. Transitions become simple cuts or slow fades, with no camera swoops |
| **No flashing** | Safety |
| **Low-power mode** | A lighter version for weak phones and old laptops |
| **Fallback** | A still image plus the text, if the browser can't run 3D |
| **Loading screen** | Something beautiful while the first scene loads, in the scene's own style |
| **Touch controls** | Phone swipes and taps work as well as a mouse |
| **Hosting for big files** | Large art on cheap storage (for example, Cloudflare R2), not in the code repo |
| **Source backups** | Source art, models and audio backed up and versioned, separate from the website code |
| **AI usage rights** | Check each AI model's terms for commercial use of what it makes |

### Navigation
- **A progress bar at the top, always visible.** It shows where you are in the story, with a marker for each scene.
- **Click or tap a marker to jump** straight to that scene; the transition fast-forwards there.
- **A menu button** with the scene list plus the plain pages (work, about, contact).
- **Keyboard:** arrow keys and space move between scenes.
- **The browser's back button works**, and each scene has its own link you can share.

### Phones
- **Designed for portrait.** Each scene gets its own phone framing (camera, layers and text placement), not a squished desktop.
- **Touch first:** swipe to move through scenes, tap instead of hover (hover effects get a tap version).
- **Safe areas:** nothing important under the notch or the home bar.
- **Text sized for phones**, with big tap targets.

### Phone heat and battery
3D can make phones hot and drain the battery. The rules:
- **Draw only when needed.** Rendering pauses when nothing is moving, when the tab is hidden, or when the scene is scrolled off-screen.
- **A frame-rate cap on phones** (30 fps where it looks fine).
- **Lower internal resolution on phones**, sharpened, so it still looks crisp.
- **Auto quality.** If the frame rate drops (a sign the phone is heating up and slowing down), quality steps down by itself.
- **Battery saver respected.** If the phone is in low-power mode, the site uses the light version.
- **Heavy effects off on phones by default:** big volumetrics, mirror reflections and huge particle counts.
- **Test:** 5 minutes on a real phone, checking heat, battery drain and frame rate.

### Fast loading (tested every stage)
**Targets:**
- First scene visible in **under 2.5 seconds** on a normal phone connection.
- Page responds to scroll and taps right away. No frozen screen while things load.
- Total first download kept small; everything else streams in later.

**How:**
- Load **only the first scene** up front. The next scene preloads quietly in the background while you watch the current one.
- Show a **low-res version instantly**, then swap in full quality when it arrives.
- Compress everything: KTX2 textures, Meshopt models, modern image formats (AVIF/WebP), short compressed audio.
- Big files on a fast CDN (Cloudflare), cached so repeat visits are near-instant.
- Phones get smaller files than desktop.

**Tests I run at every check:**
- **Lighthouse / PageSpeed** (Google's free speed test) for mobile and desktop.
- A **throttled "slow 4G" phone test** to see the worst case.
- **Download size per scene**, so nothing creeps up unnoticed.
- A real-phone test on your phone.
- If a scene misses a target, it's fixed before moving on.

### iPhone vs Android
The two behave differently, so every scene is tested on both.

| Area | iPhone (Safari) | Android (Chrome) | Our rule |
|---|---|---|---|
| Sound unlock | Audio only starts after a tap; the silent switch can mute it | Also needs a tap, but is less strict | Sound starts on the first tap, and the mute button reflects the real state |
| Built-in voices (text-to-speech) | Different voice set and quality | Different voice set and quality | Don't rely on built-in voices; use **pre-made voice files** so it sounds the same everywhere |
| Voice input (speech recognition) | Support is limited and less reliable | Better support | Voice commands are always optional, with a tap/scroll fallback |
| Graphics memory | Tighter limits; too-big textures can crash the tab | Varies a lot by phone | Phone-sized textures, plus a memory budget per scene |
| WebGPU | Newer and still catching up | Wider support | Always keep the WebGL fallback |
| Low-power mode | Can cut frame rate in half on its own | Battery saver varies | Animation is time-based, so it never runs in slow motion |
| Fullscreen and vibration | Limited | Supported | Never rely on them for anything important |

**Test devices:** at least one iPhone and one Android phone, every stage. Exact current limits get re-checked at each test (they change with OS updates).

### Voice (optional)
🟡 **GATE 14V:** do you want voice? "No voice" ends it.
- **Narration:** a voice guide that talks through each scene. Made with an AI voice (for example, ElevenLabs) or your own voice, **pre-rendered as audio files**, so it sounds identical on iPhone and Android. It goes through the mixer like every other sound.
- **Custom voice model:** your voice (or a character voice) cloned or designed once, then used for every line. License and consent checked.
- **Voice commands** ("next", "go back", "show me the work"): an optional extra, never the only way to move.
- **Captions:** every spoken line has on-screen text.

### Localization (other languages)
Recorded voice means **one set of audio files per language**, so languages get planned up front.

🟡 **GATE 14L:** which languages? "English only" ends it.
- **Text:** all on-screen words live in one translation file per language, never baked into images or 3D art.
- **Language picker:** auto-detects the visitor's browser language, with a manual switch in the menu.
- **Voice per language:**
  - **Easy default: ElevenLabs.** It speaks many languages in the **same voice** (including a cloned one) and can dub existing lines, so a non-expert can do it.
  - Native-speaker check for each language before it ships.
- **Captions** in every language.
- **Only the chosen language loads**, so extra languages never slow the site down.
- **Layout room:** some languages run 30%+ longer, so text boxes stretch. Right-to-left languages (Arabic, Hebrew) and fonts with the right characters are checked if those are picked.
- **SEO:** each language gets its own page address, so Google shows the right one.

---

## Performance budget (applies to every stage)

It's a web page, so it must run smoothly on phones too.

| Rule | Why |
|---|---|
| Two quality levels: desktop and phone | A high-end desktop GPU and a phone are worlds apart |
| Only the current screen is fully loaded; the next one loads in the background | Fast first load |
| Compressed textures (KTX2) and models (Meshopt) | Smaller downloads and less memory |
| Bake lighting where possible | Saves the processor and graphics card |
| Heavy effects (volumetrics, reflections) at lower resolution | Big savings, barely visible |
| Target 60 fps desktop, 30+ on phone | Smooth feels premium |
| A test on your phone every stage | Catch problems early |
| No hard flashing anywhere | Safety |

---

## Things I verify before we rely on them
- Newer and better options at every check (the standing rule)
- The current best free WebGPU particle setup for three.js
- Whether a three.js MCP exists that helps me build and inspect scenes directly
- The current Seedance version and price on fal, plus the best free local video model
- The current best LoRA trainer on fal for each style
- Current iPhone/Android browser limits (WebGPU, audio, speech, memory) at every test

---

## Where we start
1. Pick the site and screen.
2. Stage 1: storyboard.
3. Then down the stages, one gate at a time.

---

## Glossary: every reference in plain English

### Tools and services
| Term | What it is |
|---|---|
| **three.js** | Free code library that draws 3D graphics in a web browser. Our engine. |
| **Unreal Engine** | Epic's game engine. Top quality, but it can't run as a normal website. Used for games and trailers. |
| **WebGL / WebGPU** | The browser's ways to use the graphics card. WebGL is older and works everywhere. WebGPU is newer and much faster for effects, but not on every device yet. |
| **fal (fal.ai)** | Pay-per-use service that runs AI models (images, video, 3D, LoRA training). We run Kling, Tripo and Seedance through it. |
| **Kling 4.0** | AI image model. Our winner for 8K key images. |
| **Topaz** | AI upscaler/enhancer. Tested and dropped (artifacts). |
| **Nano Banana** | Google's AI image model. Good for edits and views, but lost our 8K tests. |
| **Seedance** | ByteDance's AI video model. Our pick for transition preview videos. |
| **Wan** | Open, free AI video model that can run on your own PC. A cheaper option. |
| **Flux / Qwen** | Open AI image models that can use LoRAs. |
| **Tripo** | AI service that turns images into 3D models. |
| **Hy3D (Hunyuan3D)** | Tencent's free image-to-3D model, which can run locally. An alternative to Tripo. |
| **Blender** | Free 3D software. We clean, unwrap, texture and export models in it. |
| **MCP** | A connector that lets me control a program directly. Blender MCP lets me work inside Blender on your PC. |
| **Blockade Labs Skybox AI** | AI tool that makes 360° sky panoramas. |
| **fSpy** | Free tool that works out the camera angle and lens from a photo. |
| **Poly Haven / ambientCG** | Free libraries of real scanned materials, skies and models. No strings attached. |
| **gltf-transform** | Free tool that shrinks 3D files for the web. |
| **three.quarks** | A particle library we tried for the desert wind. It looked bad, so it's retired. |
| **Web Audio / Howler.js / Tone.js** | The browser's built-in sound engine, plus two free helper libraries for playing and mixing sound. Our audio stack. |
| **ElevenLabs** | AI voice service: realistic voices, voice cloning and dubbing in many languages. The easy pick for non-experts. |
| **Localization** | Making the site work in other languages: text, voice, captions and layout. |
| **Mixer** | Sliders that set how loud each type of sound is. |
| **Wwise / FMOD** | Game audio engines. FMOD has an official web version. Wwise on the web is heavy and has no ready three.js link. Likely our own audio system instead. |

### 3D model terms
| Term | What it is |
|---|---|
| **Mesh / model** | The 3D shape, made of many small flat faces. |
| **GLB / glTF** | The standard 3D file for the web: shape, textures and materials in one file. |
| **Multi-view** | Giving Tripo 4 pictures of the same object (front, left, back, right) so it builds every side correctly. |
| **Retopology** | Tracing a clean, light mesh over a lumpy, detailed one. |
| **Bevel** | A tiny rounded edge so corners catch the light like real objects. |
| **UV / UV unwrap** | The model's surface unfolded flat, like a cardboard box, so a picture can wrap onto it. |
| **Texel density** | Pixels per meter of surface. Even density means nothing looks blurrier than the rest. |
| **Bake** | Saving lighting, shadows or detail into a texture image ahead of time, so the page does less work. |
| **Gray block** | A rough version made of plain shapes to test the layout and camera before art goes in. |

### Texture terms
| Term | What it is |
|---|---|
| **PBR** | Physically based rendering: a set of texture maps that tell the engine how a surface reacts to light, so it looks real in any lighting. |
| **Base color (albedo)** | The surface's true color, with no shadows. |
| **Normal map** | Fakes small bumps and dents. Use the "GL" version for three.js. |
| **Roughness** | How matte or shiny each spot is. |
| **AO (ambient occlusion)** | Soft darkness in cracks and corners. |
| **Height / displacement** | Real surface depth. Usually baked into the normal map for the web. |
| **Metallic** | Whether a spot is metal. |
| **Emissive** | Parts that glow. |
| **ORM** | AO, roughness and metallic packed into one image to save memory. |
| **Tiling** | A texture that repeats seamlessly across a surface. |
| **Projection** | Shining the key image onto the model like a projector, to copy its exact look. |
| **KTX2 / Meshopt** | Compression formats that make textures and models download faster. |

### Scene and lighting terms
| Term | What it is |
|---|---|
| **Skybox** | A 360° picture wrapped around the scene as the sky. |
| **HDR / HDRI** | An image that stores real light brightness, so it can light a scene. |
| **Parallax** | Near things move faster than far things when the camera moves, which gives depth. |
| **Key light** | The main light, like the sun. |
| **Dynamic lighting** | Light that changes live (on hover, on scroll, time of day). |
| **Volumetrics / air density** | Light visible in the air: god rays, glowing mist. Beautiful but expensive. |
| **Fog / haze** | Air getting thicker with distance. Cheap and adds depth. |
| **Bloom** | A soft glow around bright spots. |
| **Tone mapping** | How the engine squeezes bright light into screen colors. Pick one and keep it. |
| **Color grade / LUT** | A final color filter that sets the mood. A LUT is the filter file. |
| **Shader** | A small program on the graphics card that decides how pixels look. All our water and ink effects are shaders. |
| **Gerstner / FFT ocean** | Two ways to simulate ocean waves in code. |
| **Particles** | Many tiny dots or sprites (dust, sand, sparks, rain). |
| **Flow field** | Invisible wind currents that particles follow, for natural swirls. |
| **npm audit** | A quick scan that checks code libraries for known security problems. |
| **License (MIT etc.)** | The rules for using a tool or asset. MIT means free to use, even commercially. |
| **SEO** | Making a site findable on Google. |
| **Lighthouse / PageSpeed** | Google's free tools that score how fast a page loads. |
| **CDN** | A network of servers around the world that delivers files from close to the visitor, so they load faster. |
| **Reduced motion** | A device setting asking sites to calm their animation. We respect it. |
| **fps** | Frames per second. How smooth it feels. |

### Video and AI terms
| Term | What it is |
|---|---|
| **LoRA** | A small add-on trained on your images that teaches an AI model one specific style or object, so everything stays consistent. |
| **Trigger word** | The keyword that switches a LoRA's style on in a prompt. |
| **Image-to-image** | An AI model that makes a new image from your image as the reference. |
| **Storyboard** | A few sketched frames showing what happens in a shot or transition. |
| **480p first** | Render video cheap and small to check it, then pay for full resolution only once it's approved. |
| **Scroll scrubbing** | The scroll position controls the animation's timeline, so scrolling back plays it in reverse. |
| **Camera rail** | A set path the camera flies along as you scroll. |
