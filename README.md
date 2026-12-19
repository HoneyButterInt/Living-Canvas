# Living Canvas

**Art that looks painted but moves like a game.**

A **Honey Brick** project.

Living Canvas is a website-building pipeline for interactive, cinematic scroll sites. Each screen is its own living scene in its own art style (ink wash, origami, paper craft, claymation, neon, photoreal). Visitors scroll through it like an interactive film, forward and backward.

It's a video game with no game: a presentation that looks as good as a cinematic and responds to you.

## What's inside

| Doc | What it covers |
|---|---|
| [Creation Pipeline](docs/CREATION-PIPELINE.md) + [stages/](docs/stages/) | Index + one file per stage: purpose, storyboard, key image, sky, models, textures, lighting, effects, editors, animation, camera, transitions, LoRAs, sound, site essentials, voice, localization, performance, glossary. Agents load only what a project needs. |
| [MCP Setup](docs/MCP-SETUP.md) | Connect Claude, ChatGPT/Codex or Gemini to the tools (fal, Blender, ElevenLabs, browser tests) so any of them can run the pipeline |
| [Toolbox](docs/TOOLBOX.md) | Every tool and technique by job: free first, MCP availability, refreshed each project |
| [Tools Log](docs/TOOLS-LOG.md) | Every approved tool with its license, cost and safety check |
| [Image → 3D Guided Pipeline](docs/Image-to-3D-Guided-Pipeline.md) | The detailed walkthrough for turning one image into a real-time 3D scene: 4-view Tripo models, Blender cleanup, UVs, PBR textures, baking, web export, sky, water and effects |

## How it works

- **Teach, decide, build:** the AI assistant teaches and pitches ideas, the creative directors decide at each 🟡 gate, and then it gets built.
- **The image is the bar:** every step is checked side by side against the approved key image. If it doesn't match, go back and fix it.
- **Any idea fits:** every part of a scene is one of six build types: flat painting, diorama cards, parallax layers, full 3D, volume/particles or shader surface.
- **Reversible by design:** scroll position is the timeline, so every transition plays backward too.

## Run it with any AI agent

`AGENTS.md` holds the rules for every agent. `CLAUDE.md` and `GEMINI.md` point to it, and ready-made MCP configs are included (`.gemini/settings.json` for Gemini CLI, plus setup commands for Claude Code and Codex in the setup doc). Each agent checks its connections at the start of a session and asks before adding any new tool.

## No starter code (on purpose)

The docs are the recipe. The AI writes fresh code for each site, built for that site. Big files (art, models, video, audio) live on storage such as Cloudflare R2, never in git.

## Standing rules

- Every stage can be skipped with one answer ("no sound" and it's done).
- Any new section can be added at any time and runs through the same stages.
- Everything gets an editor: sliders, not code.
- Every tool gets checked for newer options, licensing and safety (official sources, security scan, no scams). Paid tools only if one-time, with price and source listed.
- Sound starts muted, with a clear on/off toggle.

## Core tools

three.js (WebGL/WebGPU) · fal.ai (Kling, Tripo, Seedance, LoRA training) · Blender (+ MCP) · Web Audio / Howler.js / Tone.js · Blockade Labs Skybox AI · fSpy · Poly Haven / ambientCG · gltf-transform

## Owner

© 2026 Honey Brick. Released under the [MIT License](LICENSE): free to use, copy and adapt, as long as the copyright notice stays.

## Status

Living document. Pipelines and tool choices are updated as we build real scenes.
