<p align="center"><img src="assets/logo.svg" width="96" alt="Rivus logo"></p>

# Rivus MCP plugin

**Convert your AI into research experts — give Claude Code, Cursor, Codex, and ChatGPT 103 hosted tools, real market data, and zero same-bar lookahead.**

General-purpose AI models guess when they lack real data, strict execution rules, and out-of-sample gates. Connecting Claude Code, Cursor, Codex, ChatGPT, Gemini CLI, and other MCP clients to the hosted [Rivus](https://rivus.global) MCP server (`https://mcp.rivus.global/mcp`, OAuth 2.1 — hosted MCP calls and Autoresearch start at Basic `$39/mo`) equips your agent to run disciplined quantitative research across US stocks, crypto, and Polymarket: **103 hosted MCP tools across 10 domains**, **101/101 WorldQuant 101 formulas**, **110 academic factors**, **130 strategy templates**, cloud ML training, **87 data fields**, Polymarket prediction-market backtesting, and paper-to-live validation. Try plain-English hunches free in the [Live Backtest Playground](https://rivus.global/playground/) (permanent `$0` Free tier, 5 daily backtests/mo across US equities/ETFs & spot BTC/ETH, no credit card) or use full web chat in [Rivus Chat](https://app.rivus.global).

<p align="center">
  <a href="https://app.rivus.global">
    <img src="assets/rivus-backtest-result.png" width="760" alt="Rivus backtest result for Sma Trend 20 Equal Weight (Preset Momentum Crypto 1D, 2021-03-01 to 2023-12-30): +153.86% total return, -39.3% max drawdown, 0.85 Sharpe, 3,099 trades, and equity curve">
  </a>
  <br>
  <sub>Real backtest output in <a href="https://app.rivus.global">app.rivus.global</a> — simulated historical analysis, not investment advice.</sub>
</p>

- **Real market data only**: research paths fail loudly when market data is missing instead of substituting synthetic data.
- **Bar T+1 execution & explicit friction**: market orders fill at Bar T+1 open (zero same-bar lookahead) using explicit slippage, funding, and venue fee schedules — including Polymarket's probability-scaled fee curve. See [Validation Methodology](https://rivus.global/methodology/).
- **Declared IS/OOS windows & Deflated Sharpe**: campaign IS/OOS windows freeze at launch, unvalidated runs are labelled `full_sample_unvalidated`, and one-shot OOS admission with Bailey & López de Prado Deflated Sharpe is available via the audit preset.
- **Daily paper-to-live parity**: completed UTC days of running paper or live engines are reconciled against deterministic simulated replay before capital scales.

## Install

Shortest path per client; all of them end with an OAuth login in your browser.

| Client | Install | Log in | Guide |
|---|---|---|---|
| Claude Code | `/plugin marketplace add rivusglobal/rivus-mcp-plugin` then `/plugin install rivus@rivus` | `/mcp` → `rivus` | [Claude Code](https://rivus.global/integrations/claude-code/) |
| Cursor | add the config below | sign in when Cursor prompts | [Cursor](https://rivus.global/integrations/cursor/) |
| Codex | `codex mcp add rivus --url https://mcp.rivus.global/mcp` | `codex mcp login rivus` | [Codex](https://rivus.global/integrations/codex/) |
| ChatGPT | Settings → Connectors → Create (`https://mcp.rivus.global/mcp`) | OAuth in browser (Plus/Pro+) | [ChatGPT](https://rivus.global/integrations/chatgpt/) |
| Gemini CLI | `gemini extensions install https://github.com/rivusglobal/rivus-mcp-plugin` | sign in when prompted | — |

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

**ChatGPT** ([full setup guide](https://rivus.global/integrations/chatgpt/)): enable **Developer Mode** under Settings → Apps → Advanced settings (ChatGPT Plus, Pro, or admin-enabled Business/Enterprise), then go to Settings → Connectors → Create and add `https://mcp.rivus.global/mcp` with OAuth login.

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

## What you can run via Rivus MCP

| Capability | Details |
|---|---|
| [Hosted MCP Tool Surface](https://rivus.global/mcp-tools/) | 103 public tools across 10 domains covering research campaigns, alpha mining, ML, backtesting, portfolio optimization, and paper/live engines |
| [US Equities](https://rivus.global/markets/us-equities/) | 5,625 symbols, fundamentals, SEC filings, ORATS options IV, Bar T+1 open fills, and Robinhood & Alpaca connectivity |
| [Crypto Perpetuals & Spot](https://rivus.global/markets/crypto/) | 284 OKX markets, 24/7 bars, historical 8-hour funding, open interest, and options IV |
| [Polymarket Prediction Markets](https://rivus.global/markets/polymarket/) | 5-second bars, dynamic prediction universes, native binary-short sizing, and probability-scaled fees |
| [Classical Alpha & Strategy Library](https://rivus.global/docs/classical-alphas/) | 101/101 WorldQuant 101 formulas, 110 academic factors, and 130 strategy templates |
| [Data Field Catalog](https://rivus.global/docs/fields/) | 87 data fields: 9 built-in bar fields + 78 external fields |
| [Validation Methodology](https://rivus.global/methodology/) | Bar T+1 open fills, one-shot OOS admission & Deflated Sharpe, explicit execution friction, and daily paper-to-live trade parity |
| [Verified Research Teardowns](https://rivus.global/research/) | Historical strategy teardowns including ideas that failed OOS gates (*simulated historical analysis, not investment advice*) |
| [Plans & Quotas](https://rivus.global/pricing/) | Free $0/mo (Live Playground & web chat, 5 daily backtests/mo, no credit card) · Basic $39/mo (1,000 MCP calls/mo, Autoresearch) · Pro $99/mo · Max $199/mo · Enterprise Custom, plus $5+ compute top-ups and pre-launch USD cost estimates |

Want a zero-login local daily CLI audit before connecting hosted MCP? Try [rivusglobal/strategy-audit](https://github.com/rivusglobal/strategy-audit).

## After login: first calls

Ask your agent to run these in order:

1. `auth_me` confirms who you are signed in as.
2. `get_agent_startup_guide` tells the agent how to work with Rivus.
3. `get_guide(topic="index")` lists the guides (campaigns, backtests, windows, costs).

Then describe the research you want, for example "backtest a momentum idea on my data window with declared IS/OOS dates", and let the agent pick the tools.

The Claude Code plugin also ships a `rivus` skill with these first calls and safety rules, so agents do not need them pasted in.

## Security & live-trading controls

- **OAuth 2.1 only**: no static API keys are stored in this plugin or your MCP config; each client authenticates through Rivus OAuth (`https://mcp.rivus.global/mcp`).
- **Never send broker secrets in MCP calls**: never paste broker passwords, exchange API keys, or private credentials into chat or tool arguments. Broker connections are configured separately in Rivus Settings.
- **Paper first, live behind interactive consent**: paper trading starts only when requested. Live trading is waitlist-gated and requires interactive legal consent inside the Rivus web app at [app.rivus.global](https://app.rivus.global) (agents cannot submit legal consent via MCP). See [Privacy Policy](https://rivus.global/privacy/) and [Terms of Service](https://rivus.global/terms/).

## Troubleshooting

- `claude mcp list` shows `rivus ... Needs authentication`: run `/mcp` in Claude Code, pick `rivus` and sign in. Then confirm with `auth_me`.
- Tools do not appear right after adding the server: restart the session. A server added mid-session is not always picked up.
- `Skipped ... has a "url" but no "type"` in a project `.mcp.json`: add `"type": "http"` to that entry.

## License

MIT
