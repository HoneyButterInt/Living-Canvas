## 16 · Site essentials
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
