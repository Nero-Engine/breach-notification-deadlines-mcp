# Data Breach Notification Deadlines

[![Data Breach Notification Deadlines MCP connector](https://glama.ai/mcp/connectors/io.github.Nero-Engine/breach-notification-deadlines/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Nero-Engine/breach-notification-deadlines)

Who to notify after a data breach and by what date: all US states, SEC, HIPAA, GDPR, UK. Sourced.

**Endpoint:** `https://breach-notification-deadlines.nerolabs.workers.dev/mcp` (MCP, Streamable HTTP)
**Sign-in:** none
**About:** https://breach-notification-deadlines.nerolabs.workers.dev/docs
**Privacy:** https://breach-notification-deadlines.nerolabs.workers.dev/privacy
**Support:** founder@neroengine.com

## Tools

| Tool | What it does |
|---|---|
| `list_capabilities` | Lists coverage (US states, US federal sector rules, countries), the date the data was last checked, and related Nero Labs Rules servers. |
| `who_to_notify` | Works out every data breach notice a company owes and the deadline for each. |
| `list_breach_laws` | Lists breach notification laws with who is covered, which data types trigger them, encryption exemptions, every notice with its deadline rule and threshold, penalties and the official source. |

## Connect

- **Claude (web or desktop):** Settings, Connectors, Add custom connector, paste the endpoint.
- **ChatGPT:** Settings, Apps and connectors, Advanced settings, switch on Developer mode, then Create, paste the endpoint, No authentication.
- **Claude Code:** `claude mcp add --transport http breach-notification-deadlines https://breach-notification-deadlines.nerolabs.workers.dev/mcp`
- **Cline:** add `"breach-notification-deadlines": { "type": "streamableHttp", "url": "https://breach-notification-deadlines.nerolabs.workers.dev/mcp" }` under `mcpServers` in cline_mcp_settings.json (see llms-install.md).
- **Gemini CLI:** `gemini extensions install https://github.com/Nero-Engine/breach-notification-deadlines-mcp`
- **Cursor, VS Code, Windsurf and others:**

```json
{ "mcpServers": { "breach-notification-deadlines": { "type": "http", "url": "https://breach-notification-deadlines.nerolabs.workers.dev/mcp" } } }
```

This repository holds the listing only (README, server.json and the Gemini CLI extension manifest). The server runs at the endpoint above.

Built by Nero Labs (Nero Engine Group Ltd, UK).
