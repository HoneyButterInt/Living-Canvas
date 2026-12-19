## 13 · Transitions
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
