# Connect YC Directory Explorer to an AI Agent

YC Directory Explorer is intentionally simple: it is an instruction-based skill that teaches an AI agent how to search and verify the public Y Combinator directory.

## What you need

- An AI agent that supports reusable skills or custom instructions
- Web-search or browser access
- Network access to `https://www.ycombinator.com`

No API key, account, database, package manager, or hosted service is required.

## Codex

Clone the repository:

```shell
git clone https://github.com/amitkumar010715/yc-directory-explorer.git
```

Then install or expose the plugin through a Codex marketplace, or copy the `skills/explore-yc-directory` directory into the skills directory used by your Codex setup. Restart Codex and begin a new chat after installing it.

Example prompt:

```text
Use $explore-yc-directory to find five active YC startups building AI tools for accounting teams.
```

For current Codex plugin packaging and marketplace options, see the [official OpenAI plugin documentation](https://developers.openai.com/plugins/build/plugins).

## Other AI agents

If the agent supports Agent Skills, copy the complete `skills/explore-yc-directory` directory into its skills folder.

If it supports only custom or system instructions:

1. Open `skills/explore-yc-directory/SKILL.md`.
2. Add its contents to the agent's custom instructions or system prompt.
3. Enable a browser or web-search tool.
4. Start with a specific request containing filters such as industry, batch, location, status, or hiring preference.

The agent must be able to open official YC company profiles. Without live web access, results may be outdated and should not be described as verified.

## Is this an MCP connector?

Not yet. This repository currently contains a skill, not an executable MCP server. It guides an AI agent in using its existing browser or web-search tools.

A future MCP version could expose structured tools such as:

- `search_companies`
- `get_company`
- `list_latest_companies`
- `compare_companies`

Until then, no server deployment, authentication, or connector configuration is necessary.

## Data and privacy

The skill searches public YC pages. It does not store search results, collect personal data, or transmit private files. Users should still review their AI platform's browser, logging, and data-retention settings.
