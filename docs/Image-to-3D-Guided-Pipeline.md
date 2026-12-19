# Living Canvas: Image → Live 3D Scene (Guided Pipeline)

**How this works:**
- I teach, you decide, and I build. At every 🟡 **GATE** I ask you questions. You answer, and that answer picks the path.
- At every ✅ **CHECK** the work gets compared to the original image.

**The one rule:** the original 8K image **is** the quality benchmark. If a step doesn't look like it, we go back and fix that step before moving on. No "close enough."

---

## The benchmark loop (used at every step)

1. **Same camera:** I render from the exact angle of the original (matched in Step 3).
2. **Side by side:** the render next to the original, at the same size.
3. **Overlay:** I lay the render over the original at 50% to compare shape and position.
4. **Color check:** I sample the same spots in both (sky, wall, water, shadow) and compare the values.
5. **Verdict:** pass, or name the exact difference and the step that fixes it, then go back to that step.

You see every comparison. You call the pass.

---

## Phase 1: The image

### Step 1: Make or pick the image
- **Tool:** Kling 4.0 image-to-image at 8K. It's our proven winner; Topaz and Nano Banana lost the tests.
- **Rule:** always use your images as references unless you say otherwise. One take at a time. No extra runs without asking.

🟡 **GATE 1: What is this image for?**
- Which page or section is it for?
- What should the viewer **do**? Look, scroll, drag, or move around it?
- What should **move**? Water, ink, particles, light, the camera?
- Is there a title or text that needs empty space?

✅ **CHECK:** you approve the final 8K image. From here on, it's locked as the benchmark.

---

## Phase 2: What kind of scene is it?

This is the biggest decision. It decides everything after it.

🟡 **GATE 2: Does the camera move?**

| Answer | What we build | Examples |
|---|---|---|
| **A. The camera stays put** (a drawing that animates) | **Background layers** (2D/2.5D), no skybox | Ink forest, origami, neon frame |
| **B. A small drift or tilt** (parallax, the feeling of depth) | Layers at different depths, plus maybe a few 3D pieces | Ring, desert |
| **C. Free orbit around an object** | **Real 3D model + skybox** | The tower |

### If A or B: the camera stays put or drifts
🟡 **GATE 2A:**
- Do the effects need to blend **into** the art? If so, the background has to be part of the effect. Example: the ink has to look like it's soaking into that same paper.
- What does scrolling do?
  - Example (ink): as you scroll, the current image **un-bleeds** off the paper while the next one **bleeds in**, maybe in blue or black ink, so the picture itself changes.

**What we build for A/B:**
1. Split the image into layers: paper/background, far, middle, near.
2. Fill in what's hidden behind each layer, so nothing has holes when the layers shift.
3. Make the effect maps. For ink that means **bleed maps**: grayscale images where dark is "ink lands first" and light is "lands last", with paper-fiber noise.
4. Write the shader, tied to scroll position:
   - ink in, ink out, color change
   - a darker edge where ink pools
   - a soft feathered fringe
5. Skip to Phase 7 (build the page).

### If C: free orbit (the 3D path)
🟡 **GATE 2C:**
- How far around does it go? 360°, or only the front half?
- How high and how low? Never under the water?
- How close can it get? This decides how sharp the textures must be.
- Does the sky turn, or only the camera? (The camera orbits and the sky stays still, plus slow cloud drift. Those are separate controls.)

---

## Phase 3: Break the image into assets (3D path)

### Step 3: Match the camera
- **Tool:** fSpy (free). It reads the image and works out the camera angle and lens.
- **Out:** a camera that Blender and three.js both use. Every benchmark check uses this camera.

### Step 4: List every asset

🟡 **GATE 3: How many models?** I list everything visible, and you confirm or change it.

| Asset | Type | How it's made |
|---|---|---|
| Hero object | 3D model | Tripo → Blender |
| Sky + far mountains | Skybox (360 picture) | Blockade Labs |
| Near cliffs or ground | Simple 3D models | Blender |
| Water | Shader (code) | three.js |
| Fog, mist, clouds moving | Effects | three.js |

Rule: if the camera gets close to it or goes around it, it's a 3D model. If it's far away and only seen from one side, it's part of the skybox.

### Step 5: Write down each material **before** building

🟡 **GATE 4: The material sheet.** For every surface, I study the original and write this down, and you approve it:

| Question | Tower example |
|---|---|
| What is it made of? | Board-formed concrete |
| Color and tint | Cool mid-gray, darker at the base |
| Matte or shiny? | Matte, a bit wetter low down |
| Surface pattern | Vertical plank lines and tie holes |
| Size of the pattern in real life | Planks about 15–20 cm wide |
| Aging | Rain streaks under ledges, grime at the water line, worn edges |
| Any metal or glow? | None |

This sheet is the target for Phase 6, so the texture isn't guessed.

---

## Phase 4: Build the model (Tripo)

### Step 6: Cut the object out
- **Who:** me
- **Out:** the object alone at the highest resolution, on plain white or transparent. No sky, no water, no reflection, no ground.
- **Why:** anything left in gets modeled too, and you end up with chunks.

### Step 7: Make the 4 views
- **Who:** me. Tripo's own "Image to Multiview" makes all 4 from one image, and each view can be fixed with a text note.
- **Order Tripo expects:** **Front (0°) → Left (90°) → Back (180°) → Right (270°)**. Left and right are the **object's own** left and right.
- **Every view must have:**
  - a straight-on camera at mid-height, no tilt
  - the same size and the same top and bottom line in the frame
  - flat, even lighting with no hard shadows
  - a white background and a square image, centered
  - the same details matching at the corners

🟡 **GATE 5:** you see all 4 side by side and approve them. A bad view gets redone. It never gets sent.

### Step 8: Run Tripo (I do it)
- **How:** Tripo multi-view to 3D, which I run through fal from here. I check for the newest Tripo version before each run.
- **Settings:**
  - highest geometry detail
  - texture on (as a color guide only)
  - PBR on
  - quad mesh on
- **Out:** a **GLB** (a 3D model in one file, with shape and textures)
- **Cost:** I tell you the price before I run it, one run at a time.

✅ **CHECK:** spin it 360°. The back matches the back view, there are no holes, and it's one piece. Then overlay it on the original from the matched camera to check the shape.

---

## Phase 5: Blender (cleanup)

### Step 9: Connect Blender (one-time setup)
- **You do:**
  1. Open Blender on the desktop.
  2. In the side panel (N key), open the **MCP** tab and click **Start server**. It must stay open while I work.
- **I do:** confirm the connection and the Blender version.

### Step 10: Import and set up
- Import the GLB.
- Set the real-world size (for example, the tower is about 40 m).
- Put the origin at the base, set +Y up, and apply transforms.
- Add the fSpy camera.

### Step 11: Clean the mesh
🟡 **GATE 6: Hard or organic?**
- **Hard** (buildings, props): I **rebuild it clean** over the Tripo model. Flat walls, square corners, small bevels so edges catch the light, and real recesses (a doorway has depth, not a black square).
- **Organic** (rocks, creatures, statues): **retopology**, meaning a clean, light mesh traced over the detailed one. The detailed one is kept to bake from.

✅ **CHECK:** no holes and no flipped faces. Then the overlay against the original: the silhouette must match.

### Step 12: UV unwrap
UVs are the surface unfolded flat, like a cardboard box, so textures wrap on cleanly.
- **UV set 1:** for the repeating material. Even density everywhere, with the pattern running the right way (vertical planks).
- **UV set 2:** for the one-off aging. Every face gets its own spot, with no overlap.

✅ **CHECK:** a checker pattern shows even squares everywhere.

---

## Phase 6: Textures (making them match)

**PBR** means a set of maps that tell the engine how a surface reacts to light, so it looks real in any lighting.

### Step 13: Get the base material
🟡 **GATE 7: Where does the texture come from?**

| Source | Best for |
|---|---|
| **Poly Haven / ambientCG** (free, scanned, 4K–8K) | Real materials: concrete, rock, wood, metal |
| **AI texture generation** | A one-off look a library doesn't have |
| **Your original image, projected onto the model** | Making the camera-facing side match the benchmark exactly |

The best match usually mixes all three: the scanned material for real detail, the original image projected from the matched camera for the exact color and aging, and AI or hand work to fill in the sides the image never showed.

### Step 14: The maps
| Map | What it does | Rule |
|---|---|---|
| Base color | The real color, with no lighting baked in | sRGB |
| Normal | Fakes small bumps | **GL version** (three.js), linear |
| Roughness | Matte vs shiny, spot by spot | Linear |
| AO | Dark in cracks and corners | Linear |
| Height | Real depth | Baked into the normal map (the web can't use height directly) |
| Metallic | Metal or not | Only if the object has metal |
| Emissive | Glows | Only if something lights up |

### Step 15: Two layers, so it's sharp up close and real from afar
- **Layer 1, repeating (4K):** the material tiled at real-world size, so it stays sharp up close.
- **Layer 2, unique (2K bake):** large shadows, rain streaks, water-line grime and edge wear, matched to the material sheet (Step 5).

### Step 16: Tune it against the benchmark
- I render from the matched camera, compare side by side, and adjust tint, roughness and dirt amount.
- I repeat until it passes. **This is where most of the time goes, and that's normal.**

✅ **CHECK:** you approve the side-by-side.

### Step 17: Bake and pack
- **Everything gets baked to plain images.** Blender's node effects are **dropped** when exported.
- **Pack:** one ORM image (R = AO, G = Roughness, B = Metal).

---

## Phase 7: World + scene (three.js)

### Step 18: Sky (3D path only)
- **Blockade Labs Skybox AI**, with your image as the style reference. You run it on your account and I write the prompt.
- **Prompt rules:**
  - Leave the hero object out.
  - Put the horizon at eye level.
  - Leave out near cliffs that will be 3D models.
- **Export:** the 8K picture plus the HDR (a picture that holds real light strength, so it lights the scene).
- **I cut it into** 6 sharp faces (4K desktop, 2K phone) and limit the camera height so the mountains don't slide.

### Step 19: Export the model
- GLB with both UV sets, compressed (KTX2 textures, Meshopt geometry), in a desktop version and a phone version.

### Step 20: Build the page
- The sky lights the scene, plus one soft light from the bright spot in the sky.
- **One** color setting (tone mapper) for the whole project. Looks are judged in the browser, not in Blender.
- The camera controls follow your Gate 2C answers.

### Step 21: Water (if there is water)
- Mirror-calm: ripple map **off**, strong reflection about one step darker, a blur pass, and fog inside the reflection.
- Lower reflection quality on phones.

### Step 22: Effects
🟡 **GATE 8: What moves?** Clouds, mist, rain, particles, light, ink, scroll triggers. You pick, I build, and every effect gets a slider so you can tune it. No hard flashing.

### Step 23: Final look
- Smooth edges (anti-aliasing), a small glow on bright spots, a color grade to match the original, and a light vignette.

✅ **FINAL CHECK:** the matched camera frame next to the original image. Then test on the desktop and your phone (frame rate, load time, look).

---

## Go-back map: if it doesn't match, where to fix it

| What's wrong | Go back to |
|---|---|
| Shape is off | Step 7 (views) or Step 11 (clean mesh) |
| Back looks wrong | Step 7 (back view) |
| Model in chunks | Step 6 (cut-out) |
| Blurry up close | Step 15 (two layers) |
| Wrong color or too clean | Step 16 (tune) |
| Dirt vanished after export | Step 17 (bake) |
| Bumps look inside-out | Step 14 (GL normal map) |
| Colors differ from Blender | Step 20 (one tone mapper) |
| Noisy water | Step 21 (ripple off) |
| Mountains slide | Step 18 (camera height) |

---

## What you hand me
1. Your answers at each 🟡 gate
2. The approved 8K image
3. The 4-view approval
4. Blender open with the MCP server started (Step 9)
5. The Blockade sky files (3D path only)
