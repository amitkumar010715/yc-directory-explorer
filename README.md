# YC Directory Explorer

A personal Codex plugin for discovering, filtering, inspecting, and comparing companies in the public Y Combinator startup directory.

## Connect it to an AI agent

This is a lightweight, skills-only plugin. It does not require an API key, database, package installation, or hosted backend.

1. Clone or download this repository.
2. Add `skills/explore-yc-directory/` to your AI agent's skills directory, or provide its `SKILL.md` as agent instructions.
3. Give the agent web-search or browser access so it can read current public YC profiles.
4. Ask: `Use explore-yc-directory to find active YC companies building AI sales tools.`

See [CONNECTING.md](CONNECTING.md) for Codex installation, generic AI-agent integration, requirements, and the distinction between this skill and an MCP connector.

## Included skill

`explore-yc-directory` returns current, verified YC company information with links to official company profiles.

## Structure

- `.codex-plugin/plugin.json` — plugin manifest
- `skills/explore-yc-directory/SKILL.md` — skill instructions
- `CONNECTING.md` — integration guide for AI agents
