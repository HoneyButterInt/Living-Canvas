# MCP setup: connecting Claude, ChatGPT/Codex or Gemini

**MCP** (Model Context Protocol) is a standard plug that lets an AI agent use outside tools directly: generate images on fal, drive Blender, make voices, test the site in a browser.

This repo ships ready-made configs so an agent can run the whole pipeline:

| Agent | Instructions file | MCP config |
|---|---|---|
| Claude Code | `CLAUDE.md` (→ `AGENTS.md`) | `.mcp.json` (created by the commands below) |
| Claude app (desktop/web) | Project instructions → paste `AGENTS.md` | **Connectors** (directory) |
| Codex CLI (ChatGPT) | `AGENTS.md` | `~/.codex/config.toml` (commands below) |
| Gemini CLI | `GEMINI.md` + `AGENTS.md` | `.gemini/settings.json` (project) |

**Keys never go in these files.** Set them as environment variables (for example `ELEVENLABS_API_KEY`) or use browser sign-in.

---

## The servers

| Server | What it's for | Stages | Source (official) | License / cost | Sign-in |
|---|---|---|---|---|---|
| **fal** | Image (Kling), video (Seedance), 3D (Tripo), LoRA training | 1, 2, 5, 11, 12 | fal.ai docs: `https://mcp.fal.ai/mcp-relay` | Service; pay per use | Browser sign-in |
| **Blender (Blender Lab)** | Drive Blender: import, clean, UV, bake, export | 5, 6 | blender.org/lab/mcp-server (official, Blender Foundation) | GPL-3.0; free | Add-on in Blender |
| **ElevenLabs** | Voice, narration, dubbing, sound effects, music | 13, 14 | ElevenLabs official MCP (`elevenlabs-mcp`) | MIT server; service is paid by plan | API key |
| **Playwright** | Automated browser tests (layout, phones, screenshots) | all checks | Microsoft (`@playwright/mcp`) | Apache-2.0; free | none |
| **Chrome DevTools** | Speed tests, performance traces, console errors | 14 (loading) | Google (`chrome-devtools-mcp`) | Apache-2.0; free | none |

Always re-check versions, licenses and prices at setup time; they change.

---

## Claude Code
Run these once in this folder. `--scope project` saves them to `.mcp.json`, so they're shared with anyone who clones the repo:
```
claude mcp add --transport http --scope project fal https://mcp.fal.ai/mcp-relay
claude mcp add --scope project elevenlabs -e ELEVENLABS_API_KEY=${ELEVENLABS_API_KEY} -- uvx elevenlabs-mcp
claude mcp add --scope project playwright -- npx @playwright/mcp@latest
claude mcp add --scope project chrome-devtools -- npx chrome-devtools-mcp@latest
```
Then:
1. Restart Claude Code in this folder and approve the project servers when asked.
2. Run `/mcp`, select **fal**, choose **Authenticate**, finish the browser sign-in.
3. Set `ELEVENLABS_API_KEY` in your environment before launching.
4. **Blender:** see the Blender section below.

## Claude app (desktop or web)
Use **Customize → Connectors**: add **fal**, **Blender** and **ElevenLabs** from the directory (or add fal as a custom connector with `https://mcp.fal.ai/mcp-relay`). Paste `AGENTS.md` into the Project instructions.

## Codex CLI (ChatGPT)
Codex reads `AGENTS.md` automatically. Add the servers once:
```
codex mcp add fal --url https://mcp.fal.ai/mcp-relay
codex mcp login fal
codex mcp add elevenlabs --env ELEVENLABS_API_KEY=$ELEVENLABS_API_KEY -- uvx elevenlabs-mcp
codex mcp add playwright -- npx @playwright/mcp@latest
codex mcp add chrome-devtools -- npx chrome-devtools-mcp@latest
```
(These are saved in `~/.codex/config.toml`.) In the ChatGPT app, use the fal app/plugin from its directory.

## Gemini CLI
`.gemini/settings.json` already lists the servers and loads `AGENTS.md`. Run `/mcp` to check, and complete fal's browser sign-in when prompted. Set `ELEVENLABS_API_KEY` first.

## Blender (all agents)
1. Blender **5.1 or newer**.
2. Install the **MCP** add-on from the official Blender Lab page (blender.org/lab/mcp-server). Enable it, then **start the server** from its panel. Blender must stay open while the agent works.
3. Connect your agent: in the Claude app use the **Blender** connector; for other agents, follow the client setup on the Blender Lab page.
4. Turn on the add-on's safety options before running code on real project files, and keep backups.

---

## Safety notes
- fal also offers one-line installer scripts. Prefer the manual commands above, or read the script before running it.
- Only add servers from the official sources in the table. Anything new goes through the rules in `AGENTS.md` and gets logged in `docs/TOOLS-LOG.md`.
