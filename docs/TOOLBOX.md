# Toolbox

What's out there, by job. **Free first.**
- **Refresh rule:** at the start of every project, and at every check, look for newer and better tools. Update this file with the date.
- **Before using anything:** official source · license · price · safety (see `AGENTS.md`). Log it in `TOOLS-LOG.md`.
- **Key:** 🟢 free · 🟡 free tier or pay per use · 🔴 subscription · **MCP** = an AI agent can drive it directly
- Last refreshed: 2026-12

---

## three.js techniques (all free)
| Technique | What it gives | Use for |
|---|---|---|
| Depth-map parallax | AI depth map → flat image moves with real depth | Ink, paper, painted scenes |
| Gaussian splats | Photoreal 3D from photos/AI; fly through it | Rooms behind portals, real places |
| Render targets | Live view of another scene inside a shape | Portals, mirrors, screens |
| Baked lighting | Film-quality light, almost free to run | Any static scene |
| GPU particles (WebGPU) | Hundreds of thousands of particles | Sand, smoke, sparks, wind |
| Instancing | Thousands of copies at little cost | Forests, crowds, grass |
| Signed-distance / raymarching shaders | Shapes and effects drawn by math | Portals, neon, magic |
| Video textures | Video playing on a surface | Previz on a card, screens |
| Decals | Stickers on surfaces | Grime, posters, damage |
| Level of detail (LOD) | Simpler models far away | Big scenes, phones |
| Post-processing stack | Bloom, grade, depth of field, grain | Final look |

## Libraries (free)
| Tool | Job | License |
|---|---|---|
| three.js | Engine | MIT 🟢 |
| Spark (by World Labs) | Splat renderer for three.js | MIT 🟢 |
| pmndrs postprocessing | Post effects | MIT 🟢 |
| Theatre.js | Timeline + keyframes editor | Check license 🟢 |
| lil-gui / Tweakpane | Slider panels | MIT 🟢 |
| Howler.js / Tone.js | Sound | MIT 🟢 |
| gltf-transform | Shrink 3D files | MIT 🟢 |

## Worlds and skies (AI)
| Tool | Job | Cost | MCP |
|---|---|---|---|
| World Labs Marble | Image/text → explorable 3D world (splats) | 🟡 free tier (4 worlds); export and commercial use need paid plans | API |
| World Labs Atlas | One image → 3D world; replacing Marble (open weights announced, verify) | Check | Check |
| Blockade Labs | 360° skies + HDR | 🟡 | — |

## Images and video (AI)
| Tool | Job | Cost | MCP |
|---|---|---|---|
| Kling (via fal) | 8K key images | 🟡 | fal |
| Seedance (via fal) | Video, previz | 🟡 | fal |
| Flux / Qwen (via fal) | Images + LoRAs | 🟡 | fal |
| Wan (local, ComfyUI) | Video + LoRAs | 🟢 | — |
| ComfyUI | Local node app for all of the above | 🟢 | — |
| Replicate / Higgsfield / Krea / Runway | Alternatives | 🟡/🔴 | Yes |

## 3D models (AI)
| Tool | Job | Cost | MCP |
|---|---|---|---|
| Tripo (via fal) | Image / multi-view → 3D | 🟡 | fal |
| Hunyuan3D (Hy3D) | Image → 3D, runs local | 🟢 | — |
| Meshy | Image → 3D + auto-rig | 🔴 | — |
| Blender | Cleanup, UV, bake, rig | 🟢 | Blender Lab |

## Post-process AI (fix and finish)
| Tool | Job | Cost |
|---|---|---|
| Upscalers (Real-ESRGAN local; SeedVR and others via fal) | Sharper, bigger images/video | 🟢/🟡 |
| BiRefNet (via fal or local) | Background removal | 🟢/🟡 |
| SAM 2 (Meta) | Cut out any object, even in video | 🟢 |
| Depth Anything | Depth maps from one image | 🟢 (license varies by model size) |
| RIFE / FILM | Smooth frame interpolation (more fps) | 🟢 |
| IC-Light | Relight an image to match a scene | 🟢 |
| Topaz | Upscale | ❌ dropped (artifacts) |

## Animation
| Tool | Job | Cost |
|---|---|---|
| Mixamo | Auto-rig + motion library | 🟢 |
| Rokoko Vision / DeepMotion / Move AI | Motion capture from video | 🟡 |
| Theatre.js | Camera + timeline keys | 🟢 |

## Sound and voice
| Tool | Job | Cost | MCP |
|---|---|---|---|
| ElevenLabs | Voice, dubbing, sound effects, music | 🔴 | Yes |
| Web Audio + Howler/Tone | Playback + mixer | 🟢 | — |

## Testing
| Tool | Job | Cost | MCP |
|---|---|---|---|
| Playwright | Automated browser checks, screenshots | 🟢 | Yes |
| Chrome DevTools | Speed traces, errors | 🟢 | Yes |
| Lighthouse / PageSpeed | Load-speed score | 🟢 | — |

---

## Coming soon: check these out
- **World Labs Atlas, open weights (early 2027):** one image → full 3D world. World Labs says they'll release the model for anyone to use, so it could run **free on our own GPU**. When it lands: check the license, test it on a key image, and play the result with Spark.

## To look into next refresh
- A three.js MCP for building/inspecting scenes
- Newest free WebGPU particle systems
- Newest local video models + LoRA trainers
- Web-ready splat tools (streaming, editing)
- AI relighting and AI texture (PBR) generators
