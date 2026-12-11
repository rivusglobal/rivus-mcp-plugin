---
name: rivus
description: Operate the hosted Rivus MCP server (alpha, ML and strategy research campaigns, backtests, paper and live engines). Use when the user asks to research signals, train models, backtest or run a strategy on Rivus.
---

# Rivus

Rivus is operated through its MCP tools. The server hosts the lifecycle guides, so read them live instead of relying on memory.

## First calls

1. `auth_me` to confirm identity. If it fails, the user has not signed in: tell them to run `/mcp`, pick `rivus`, and authenticate.
2. `get_agent_startup_guide` for the catalog tier, resume context and next actions.
3. `get_guide(topic=...)` for the task: `alpha-research`, `ml-research`, `strategy`, `live-execution`, `backtest-config`, `portfolio-optimizer`.

## Rules

- Research campaigns go through an interview and a brief. Ask the user the interview questions and submit their own words. Never invent a user quote or answer a time-axis or capital question for them. Launch only after the user agrees to the brief, with the same `campaign_id` and `brief_token`.
- Never send broker credentials or API secrets to Rivus.
- `promote_strategy(to="live")` trades real money immediately and `restart_engine`, `delete_ml_model` and `delete_ml_job` cannot be undone. Call them only on the user's explicit request.
- Never fabricate market data or results. If Rivus returns an error or a `blockers` entry, report it. Do not work around `GATE_FAILED`.
- Campaigns outlive the session. Poll `get_research_campaign`, and stop one with `stop_research_campaign`, not by abandoning it.
