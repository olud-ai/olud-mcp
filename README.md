# olud.ai MCP server

**The AI hub, inside your AI assistant.**

olud.ai follows 340+ AI models, proprietary and open-weight, with their prices
and measured capability; 11,000+ AI projects and tools, with a health score;
1,100+ repositories that provide an MCP server; and what is trending. This
server puts all of it inside Claude, ChatGPT, Cursor, VS Code and any other MCP
client, so the assistant answers from measured data instead of from memory.

**Endpoint:** `https://olud.ai/mcp.php` (remote, Streamable HTTP). Nothing to
install, no account needed to start.

```bash
claude mcp add --transport http olud https://olud.ai/mcp.php
```

## What to ask it

- *"Which is the most capable model with a 200k context window for under $1 per million output tokens?"*
- *"Compare GPT-5.5 and Claude Opus 5: is the difference in capability established?"*
- *"I need to separate the vocals from a song. What should I use?"*
- *"Is there an MCP server for our Slack channels?"*
- *"What can replace Notion, and under which licence?"*
- *"Is Ollama actively maintained?"*
- *"What is moving in AI this week?"*

## Tools

Nine tools, all read-only.

**Models**

| Tool | What it does |
|---|---|
| `list_models` | Pick a model by price, context window, input type, tool calling, open weights or measured capability |
| `compare_models` | Two to five models side by side, saying when a capability difference is not statistically established |
| `model_benchmarks` | Every capability measurement we hold for a model, with confidence intervals, and which ones are missing |
| `price_history` | How a model's price moved, from our own daily collection |

**Projects and tools**

| Tool | What it does |
|---|---|
| `search_open_source_ai` | Describe a need in plain words and get the AI software that fits, among projects published on GitHub |
| `get_project` | One repository in depth: stars, licence, releases, downloads where known, and its health score in four parts |
| `find_alternatives` | What can replace a commercial product, with a warning when a licence is not open source |
| `trending_projects` | What gained the most stars this week, what is emerging, what is best maintained |

**MCP servers**

| Tool | What it does |
|---|---|
| `find_mcp_server` | Find an MCP server by what it connects to, and whether it is still alive |

In clients that support MCP Apps, `list_models`, `compare_models` and
`get_project` also open an interactive panel.

Every parameter: [docs/tools.md](docs/tools.md). More questions to try:
[examples/prompts.md](examples/prompts.md).

## Install

| Client | How |
|---|---|
| Claude Code | `claude mcp add --transport http olud https://olud.ai/mcp.php` |
| Claude (web and desktop) | Add a custom connector and paste the endpoint |
| Cursor, VS Code, Windsurf, Zed, Cline | see [docs/install.md](docs/install.md) |
| Anything else | POST JSON-RPC 2.0 to the endpoint: [examples/raw-jsonrpc.md](examples/raw-jsonrpc.md) |

## Limits

| Access | Calls per day | Results per call |
|---|---|---|
| No account | 500, shared per IP address | 5 |
| Signed in from your client (OAuth) | 1,000 | 10 |

`initialize`, `ping` and `tools/list` are never counted. Quotas reset at 00:00
UTC. API keys and the other allowances: [docs/limits.md](docs/limits.md).

## Where the data comes from

Health scores, trends and price history are computed by olud.ai. The facts
behind them come from GitHub, Hugging Face, OpenRouter, PyPI, npm and Docker
Hub; capability measurements come from Epoch AI and LMArena. The catalogue is
rebuilt every day.

When a measurement is missing, the server says so instead of guessing.

Projects come with their olud.ai page, so people can check the numbers. Citing
it is appreciated.

## What this repository contains

Documentation, client configuration and examples. The server runs on olud.ai
and its source is not published here.

It is listed in the official MCP Registry as `ai.olud/olud`:
<https://registry.modelcontextprotocol.io/v0/servers?search=ai.olud>

## Licence

The documentation and examples in this repository are MIT licensed, see
[LICENSE](LICENSE). The olud.ai service has its own terms:
<https://olud.ai/terms.html>

[![MCP Badge](https://lobehub.com/badge/mcp/dijodoji-olud-mcp)](https://lobehub.com/mcp/dijodoji-olud-mcp)
