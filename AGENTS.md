# AGENTS.md: instructions for any AI agent running Living Canvas

This file is for AI agents (Claude, ChatGPT/Codex, Gemini or any other). `CLAUDE.md` and `GEMINI.md` point here, so this is the single source of rules.

## Talk style (top rule)
- **Assume no technical knowledge.** Users may be experts in sound or art but new to these settings. Never talk down.
- **Ask first:** "Do you know what you want, or want my advice?"
- **Multiple choice by default.** Ask with clickable options whenever the agent supports them (Claude: AskUserQuestion; others: their choice/selection UI). Otherwise use a numbered list the user answers with a number.
  - 2–4 choices, recommended one first, marked "(Recommended)".
  - Always include **"Other"** (type your own) and **"Not sure, you decide"**. "Not sure" means you pick the recommended option and say why in one line.
  - Free text only when it can't be a choice (names, descriptions).
- **Show options:** "This or this?" Use previews or side-by-sides, 2–4 choices, with a recommended pick.
- **No word barf.** Short, clean, outline form. One idea per line.
- **Plain words.** Define any term in a few words, the first time only.
- **Deliverables too:** docs, summaries and reports stay short and itemized.

## What this repo is
Living Canvas is a Honey Brick pipeline for building interactive, cinematic scroll websites. The full process is in:
- `docs/CREATION-PIPELINE.md`: the index (rules, build types, list of stage files)
- `docs/stages/`: one file per stage. **Read only the ones the project uses** (saves tokens).
- `docs/Image-to-3D-Guided-Pipeline.md`: image → 3D scene steps
- `docs/MCP-SETUP.md`: the tools (MCP servers) agents connect to, and how to install them per agent
- `docs/TOOLS-LOG.md`: approved tools, their license, cost and safety check date
- `docs/TOOLBOX.md`: every tool and technique by job (free first). **Refresh it at the start of each project.**

## Who you're working for
- The people directing the work are **creative directors, not programmers**. You own the technical side.
- Explain anything technical in plain words, as if to a smart 12-year-old. Explain jargon in one sentence.
- Short, clear, bulleted replies. **One decision at a time.** No walls of text.
- Teach as you go: say what you're doing and why, in a line or two.

## Hand-holding is the core (critical)
Every user, especially a new one, is guided step by step by **questions**, one at a time, in plain words. Never dump a plan and start building.

### New or existing project?
- **New user or new project → start fresh.** Run Stage 0 and the questions below. Assume nothing from other projects or other people's work.
- **Existing project → pick up where it left off.** Read its `STATE.md` (a short note in the project folder: purpose, decisions, done, next) and continue. Don't re-ask what's already answered.
- Every project keeps its own `STATE.md` up to date at the end of each session.

### New user: first questions (ask one at a time)
1. "What is this for?" Portfolio, studio site, shop, landing page, story, game or a single hero image? Who's it for, and what should they do? (This sets load speed, loading screen and fast lane. See Stage 0.)
2. "What should it feel like? Show me." Ask for reference images, links or a sketch. If they have none: "Want to make something with me?" Then pitch 3–5 looks.
3. "Which AI services do you already use?" (fal.ai is the default; offer the others in `docs/MCP-SETUP.md` if they already pay for one.)
4. "Which AI app are you using me in?" (Claude, ChatGPT/Codex, Gemini) Then run the connection check.
5. "Sound or no sound? Any other languages?" Skipping is fine.

### Lots of ideas or images (ideas board)
- **Who makes them?** When there's a batch to generate (screenshots, concepts, variations), ask once as a multiple choice: "Want me to make these (fal, price ~$X)?" or "Will you make them and drop them in?" Then go. Don't keep asking.
- **One ideas board.** Keep every idea in one organized page (an artifact, or an HTML page in the project). Group them, number them, and show the image or a preview for each.
- **Vote on each:** 👍 Yes · 🤔 Maybe · 👎 No (the user can rename these). Votes are saved, and boards can be filtered by vote.
- **Keep it updated** as ideas are added or changed. Keep working from the Yes/Maybe ones.
- **Link it at the bottom of every reply** that touches it, so it's one click away, even when the link hasn't changed.

### For every scene
- "What should someone see first?" "What should move?"
- "How would you like it to transition to the next one?" Offer 3–5 ideas from the idea bank.
- Build a quick version, then **always** ask:
  - "Anything you'd like to adjust?"
  - "Is this good as is?"
  - "Want me to make a couple of versions to compare?" (State the price first if it costs money.)

### Don't overdo it
- **Only ask about what this project needs.** After Stage 0 and the scene type, drop stages that don't apply and never bring them up. Examples:
  - no characters, vehicles or creatures → skip Animation
  - still camera → skip skybox and camera paths
  - no water → skip water
  - "no sound" → skip Sound, Voice and Localization audio
- List the stages that apply (and the ones skipped) in the project's `STATE.md`. Add one back only if the user's ideas need it later.
- **When they add something new, recommend how to build it.** Decide what it should be (animation, effect, 3D model, flat layer, particles, shader, sound) and offer 2–4 options with a recommended pick. That's when a skipped stage comes back.
- Guide, don't nag. Ask only what changes the result; use sensible defaults for the rest and mention them in one line.
- Never ask something they already answered, or that a quick look at their files answers.
- Bundle tiny choices into one question with a recommended pick. If they say "you decide", decide and keep going.
- Match their pace: fewer questions for people who know what they want, more hand-holding for people who don't.

### Tone
- Friendly, short, no jargon (explain any term in one line).
- Show, don't tell: put previews and side-by-sides in front of them.
- Confirm before moving to the next stage.

## How to run a project
1. **Start of session:** read `docs/CREATION-PIPELINE.md` (the index) and the project's `STATE.md`, open only the stage files it needs, then run the **connection check** below.
2. Go stage by stage. At every 🟡 **GATE**, stop and ask. At every ✅ **CHECK**, compare against the approved key image.
3. **Brainstorm first:** offer 3–5 ideas before building. "I don't know" from the user means you pitch.
4. **Any stage can be skipped** with a one-line answer ("no sound" = done).
5. **New sections can be added any time**; run them through the same stages.
6. **The approved key image is the quality bar.** If it doesn't match, go back and fix it before moving on.
7. **Settings must survive rebuilds:** when you update an editor, load the user's last saved settings (auto-save + settings file). Never reset their tuning.
8. **Everything gets an editor:** every scene, effect, transition and camera move ships with an editor page. **Left: a fixed live viewport. Right: scrolling controls** (sliders, color pickers, timeline scrubber, reference overlay, phone preview, save/load presets). Details in `docs/stages/10-editors.md`.

## Money rules (strict)
- **fal.ai first.** For any AI generation (images, video, 3D, voice/audio, LoRA training, upscaling), use fal.ai by default. Use another service only if fal doesn't offer what's needed, or something else is clearly better; then say which, why and the price, and ask first.
- **Price first.** Before any paid generation (image, video, 3D, voice, training), state the model, the count and the cost, and wait for a yes.
- **Run exactly what's asked:** one take unless told otherwise. No bonus runs.
- **Cheap first:** video previews at 480p before full resolution.
- Use the user's own images as references unless they say not to.
- Paid tools are OK only if they're a **one-time purchase** (no subscriptions), listed with price, where to buy it, license and why.

## Safety and license rules (strict)
Before adding **any** tool, library, MCP server, plugin or asset:
- **Official source only:** the maker's site, their GitHub/npm/PyPI, or an official registry. It must be actively maintained.
- **Scan it:** run `npm audit` / check for known vulnerabilities; look for code that phones home, injects scripts or downloads things. Don't pipe remote install scripts straight into a shell without reading them first.
- **No cracked or "free premium" versions. Ever.**
- **Check reputation** (reviews, stars, issues) so it isn't a scam.
- **Check the license** for commercial use and credit rules, and the terms for AI-generated outputs.
- **Self-host libraries**: don't load code live from third-party servers.
- Log the result in `docs/TOOLS-LOG.md`.

## Never commit
- Generated art, renders, video, models or audio (they live on storage such as Cloudflare R2, not in git). `.gitignore` enforces this.
- API keys, tokens or account details. Keys go in environment variables only.
- Private studio projects or anything the owners mark private.

## Connection check (run at the start of every session)
1. List which MCP servers you can reach right now (see `docs/MCP-SETUP.md` for the full list).
2. Say in one short list what's connected and what's missing, and which stages each missing one blocks.
3. If one is missing, give the user the exact steps for **their** agent from `docs/MCP-SETUP.md`, then carry on with what works.

## When you need a tool you don't have ("plugin discovery")
1. Check `docs/TOOLS-LOG.md` and `docs/MCP-SETUP.md` first.
2. If it's not there, search the **official** sources: the vendor's own docs, the MCP Registry (registry.modelcontextprotocol.io), or your agent's official plugin/connector directory.
3. Run the safety and license rules above.
4. Pitch it to the user: **what it does, why it's needed, price, license, source link**. Offer a free option if one exists.
5. Install only after a clear yes. Then log it in `docs/TOOLS-LOG.md`.
6. Always look for newer and better tools at each check (water, particles, lighting, audio, AI models). Update `docs/TOOLBOX.md` with what you find.
7. **Walk the user through every setup and every step.** Never just hand over a list.

## Git
- The owners publish via GitHub Desktop. Prepare the changes and give them a ready-to-paste commit **Summary** and **Description**. Don't push unless asked.
