# olud.ai MCP server

Give your AI assistant a live catalogue of open-source AI.

`olud.ai` tracks 12,290 open-source AI projects and 424 AI models with their
prices. This MCP server puts that catalogue inside Claude, ChatGPT, Cursor,
VS Code and any other MCP client, so the assistant can answer from measured
data instead of from memory.

**Endpoint:** `https://olud.ai/mcp.php` — remote, Streamable HTTP, no install,
no API key required to start.

```bash
claude mcp add --transport http olud https://olud.ai/mcp.php
```

## What it is good at

- *"What are the open-source alternatives to Notion?"*
- *"Which AI model gives me a 200k context window for under $1 per million output tokens?"*
- *"Is LibreChat actively maintained, and what licence is it under?"*
- *"What open-source AI projects are accelerating this week?"*

The assistant gets stars, forks, licence, language, a maintenance health score,
recent releases, star growth over the last day and week, model prices per
million tokens, context windows and tool-calling support — each with the page
on olud.ai to cite.

## Tools

| Tool | What it does |
|---|---|
| `search_open_source_ai` | Search 12,290 open-source AI projects by name, topic or what they do ("OCR", "text to speech", "vector database", "local LLM runner"). Returns stars, licence, language, a health score and the project page on olud.ai |
| `get_project` | Full record for a single project: stars, forks, language, licence, topics, health score with its breakdown, stars gained over the last day and week, and recent releases |
| `find_alternatives` | Given a commercial product (Midjourney, GitHub Copilot, Notion, Zapier, ChatGPT…), return the open-source alternatives we track, with their licence and repository |
| `list_models` | Catalogue of AI models with context window, price per million tokens (input and output), provider, modality and tool-calling support |
| `trending_projects` | Projects currently accelerating |

Full reference with every parameter: [docs/tools.md](docs/tools.md).

## Install

| Client | How |
|---|---|
| Claude Code | `claude mcp add --transport http olud https://olud.ai/mcp.php` |
| Claude Desktop | Settings -> Connectors -> Add custom connector -> paste the URL |
| Cursor, VS Code, Windsurf, Zed | see [docs/install.md](docs/install.md) |
| Anything else | POST JSON-RPC 2.0 to the endpoint — [examples/raw-jsonrpc.md](examples/raw-jsonrpc.md) |

## Limits

Usable without an account. Anonymous calls share one daily allowance per IP
address; a free key gives you an allowance counted for you alone and doubles
the results per call.

| Plan | Calls per day | Results per call |
|---|---|---|
| No key (anonymous) | 500, shared per IP | 5 |
| Free key | 200 | 10 |
| Dev | 2,000 | 25 |
| Pro | 20,000 | 50 |
| Org | 200,000 | 100 |

Only real tool calls count. `initialize`, `ping` and `tools/list` are free and
are never counted against the quota — restarting your editor costs nothing.
Quotas reset at 00:00 UTC. Details: [docs/limits.md](docs/limits.md).

## What this repository contains

Documentation, install recipes, client configuration and usage examples.

The server itself runs on olud.ai and its source is not published here: it is
tied to our data pipeline, our ranking algorithms and our billing. This
repository is the integration surface, not the engine.

## Data and attribution

Scores and indices are computed by olud.ai. Contextual facts come from public
sources: GitHub, Hugging Face, OpenRouter, PyPI, npm, Docker Hub. The catalogue
is refreshed daily.

Every result carries the olud.ai page for the project or model. Citing it is
appreciated and lets people check the numbers.

## Registry

Published in the official MCP Registry as `ai.olud/olud`:
<https://registry.modelcontextprotocol.io/v0/servers?search=olud>

## Licence

The documentation and examples in this repository are MIT licensed — see
[LICENSE](LICENSE). The olud.ai service itself is governed by its own terms:
<https://olud.ai/terms.html>
