# GEMINI.md

Follow all rules in `AGENTS.md`. It is the single source of instructions for every agent. (`.gemini/settings.json` also loads `AGENTS.md` as context.)

Gemini-specific notes:
- MCP servers for this project are in `.gemini/settings.json`. Run `/mcp` to see what's connected.
- Remote servers with browser sign-in (fal) authenticate on first use, or via `/mcp auth`.
