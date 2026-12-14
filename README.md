# Apify Reddit Scraper — agent skill

A portable [`SKILL.md`](skills/apify-reddit-scraper/SKILL.md) that teaches Claude Code, Codex, Cursor, Gemini CLI, Windsurf and any other [agentskills.io](https://agentskills.io/specification)-compatible agent how to pull Reddit data with the [Reddit Scraper](https://apify.com/harshmaur/reddit-scraper) Apify Actor: keyword search across Reddit or inside one subreddit, whole-subreddit listings, post permalinks with full comment threads, user histories and community info, with date windows and optional delivery into Slack, Notion, Google Sheets or Airtable through Apify MCP connectors.

The same skill is submitted to [apify/awesome-skills](https://github.com/apify/awesome-skills) as `apify-reddit-scraper`.

## Install

Claude Code plugin (skill plus the hosted Apify MCP tool):

```
/plugin install apify-reddit-scraper --marketplace harshmaur/apify-reddit-scraper-skill
```

Any agent that reads skills:

```bash
npx skills add https://github.com/harshmaur/apify-reddit-scraper-skill
```

Or copy `skills/apify-reddit-scraper/` to `~/.claude/skills/apify-reddit-scraper` (Claude Code) or `~/.codex/skills/apify-reddit-scraper` (Codex).

## Auth

Either `apify login` (Apify CLI) or `export APIFY_TOKEN=...` from [Apify Console → Integrations](https://console.apify.com/settings/integrations). Agents that prefer MCP can instead connect to `https://mcp.apify.com/?tools=harshmaur/reddit-scraper`.

## What it teaches the agent

- Which input field matches the request: `searchTerms`, `withinCommunity`, `subredditUrls`, `startUrls`, date filters, comment crawling.
- Turning a descriptive topic into literal Reddit keywords (Reddit search is not semantic).
- Cost estimation before running (pay per result, $0.02 per run + $0.002 per item).
- The traps: permalinks in `subredditUrls` silently return nothing, the ~1,000-post ceiling per listing, fields that can be `null`.
- Reading the output: `dataType` rows for posts, comments, communities and users.
- Saving AI-ready files for LLM fine-tuning (JSONL) and RAG (markdown) with `outputFormat`.
- Setting up recurring monitoring with Apify Schedules and MCP-connector delivery.

## Contents

- `skills/apify-reddit-scraper/SKILL.md` — triggers, workflow, routing, troubleshooting
- `skills/apify-reddit-scraper/references/input-mapping.md` — user intent → input field table with worked examples
- `skills/apify-reddit-scraper/references/gotchas.md` — cost tables, traps, error recovery, MCP delivery fields
- `skills/apify-reddit-scraper/agents/openai.yaml`, `assets/` — Codex-facing metadata and icons
- `.claude-plugin/`, `.mcp.json` — Claude Code plugin and marketplace manifests

## Source Actor

- Store page: https://apify.com/harshmaur/reddit-scraper
- API id: `harshmaur~reddit-scraper`

Disclosure: the skill routes to a paid Actor built by the author. No affiliate links.
