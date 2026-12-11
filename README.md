<p align="center"><img src="assets/logo.svg" width="96" alt="Rivus logo"></p>

# Rivus MCP plugin

Real-data quant research from your coding agent. This plugin connects Claude Code, Codex, Cursor and Gemini CLI to the hosted [Rivus](https://rivus.global) MCP server (`https://mcp.rivus.global/mcp`), so the agent can run alpha research, ML research and strategy backtests, and paper-trade the results.

- **Real data only**: research paths fail loudly when market data is missing instead of substituting synthetic data.
- **Costs modelled**: backtests take an explicit fee model plus slippage and funding.
- **Declared IS/OOS windows**: a campaign's windows are frozen at launch, and a result with no OOS window is labelled `full_sample_unvalidated`.
- **Paper first**: broker credentials and live order placement stay outside the MCP server.

**Not an MCP user?** Start straight in Rivus web chat at <https://app.rivus.global>, nothing to install.

No API keys are stored here; each client signs in to Rivus through OAuth.

## Install

Shortest path per client; all of them end with an OAuth login in your browser.

| Client | Install | Log in |
|---|---|---|
| Claude Code | `/plugin marketplace add rivusglobal/rivus-mcp-plugin` then `/plugin install rivus@rivus` | `/mcp` → `rivus` |
| Codex | `codex mcp add rivus --url https://mcp.rivus.global/mcp` | `codex mcp login rivus` |
| Cursor | add the config below | sign in when Cursor prompts |
| Gemini CLI | `gemini extensions install https://github.com/rivusglobal/rivus-mcp-plugin` | sign in when prompted |

More options and other clients are below.

**Claude Code**
```
/plugin marketplace add rivusglobal/rivus-mcp-plugin
/plugin install rivus@rivus
```
Then `/mcp` → `rivus` to log in. Without the plugin: `claude mcp add --transport http rivus https://mcp.rivus.global/mcp`

**Codex**: `codex mcp add rivus --url https://mcp.rivus.global/mcp`, install this repo as a plugin, or add to `~/.codex/config.toml`:
```toml
[mcp_servers.rivus]
url = "https://mcp.rivus.global/mcp"
```
then `codex mcp login rivus`.

**Cursor**: install as a plugin, or add to `.cursor/mcp.json`:
```json
{ "mcpServers": { "rivus": { "url": "https://mcp.rivus.global/mcp" } } }
```

**Gemini CLI**: `gemini extensions install https://github.com/rivusglobal/rivus-mcp-plugin`

**VS Code** (`.vscode/mcp.json`):
```json
{ "servers": { "rivus": { "type": "http", "url": "https://mcp.rivus.global/mcp" } } }
```

**Windsurf**: open Cascade MCP menu → Open MCP config file (`~/.config/devin/mcp_config.json`, or `~/.codeium/windsurf/mcp_config.json` on older builds):
```json
{ "mcpServers": { "rivus": { "serverUrl": "https://mcp.rivus.global/mcp" } } }
```

**OpenCode** (`opencode.json`):
```json
{ "mcp": { "rivus": { "type": "remote", "url": "https://mcp.rivus.global/mcp" } } }
```
then `opencode mcp auth rivus`.

**Claude Desktop and stdio-only clients**: in Claude Desktop, add `https://mcp.rivus.global/mcp` directly under Settings → Connectors (remote OAuth). For stdio-only clients:
```json
{ "mcpServers": { "rivus": { "command": "npx", "args": ["-y", "mcp-remote", "https://mcp.rivus.global/mcp"] } } }
```

## After login: first calls

Ask your agent to run these in order:

1. `auth_me` confirms who you are signed in as.
2. `get_agent_startup_guide` tells the agent how to work with Rivus.
3. `get_guide(topic="index")` lists the guides (campaigns, backtests, windows, costs).

Then describe the research you want, for example "backtest a momentum idea on my data window with declared IS/OOS dates", and let the agent pick the tools.

The Claude Code plugin also ships a `rivus` skill with these first calls and safety rules, so agents do not need them pasted in.

## Troubleshooting

- `claude mcp list` shows `rivus ... Needs authentication`: run `/mcp` in Claude Code, pick `rivus` and sign in. Then confirm with `auth_me`.
- Tools do not appear right after adding the server: restart the session. A server added mid-session is not always picked up.
- `Skipped ... has a "url" but no "type"` in a project `.mcp.json`: add `"type": "http"` to that entry.

## License

MIT
