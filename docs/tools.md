# Tool reference

Generated from the server's own `tools/list` response. To get the current
version at any time:

```bash
curl -s -X POST https://olud.ai/mcp.php \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

This call is free: it is not counted against any quota.

## `search_open_source_ai`

Find AI software for a need, among 11,000+ projects published on GitHub. Describe it in plain words: a task ("transcribe meeting recordings", "remove the background of product photos"), a category ("vector database", "agent framework", "OCR"), a project or organisation name ("ollama", "hugging face"), with constraints if any ("rust", "self-hosted"). Ranked by relevance first, then adoption and maintenance; archived repositories, tutorials and link lists are pushed down unless you ask for them. Each result has stars, stars gained this week, licence, language, a 0-100 health score and its page on olud.ai; license_caveat flags a licence that is missing, non-standard or not open source.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | The need, category or name, in plain English words (the catalogue is indexed in English). |
| `language` | string | no | Only projects mainly written in this language, e.g. "python", "rust", "typescript". |
| `license` | string | no | Only this licence: an SPDX id or its beginning ("MIT", "Apache", "GPL"), or "permissive" for MIT, Apache, BSD and similar. |
| `min_stars` | integer | no | Only projects with at least this many GitHub stars. |
| `limit` | integer | no | How many results to return. Default 10, capped by the caller's allowance: 5 without sign-in, 10 once signed in. |

## `get_project`

Everything we hold on one repository: description, stars and stars gained over the last day and week, forks, language, licence, topics, creation and last-push dates, recent releases, adoption signals where known (Docker pulls, npm and PyPI downloads), and the health score with the four parts it is built from (activity, momentum, community, maintenance). Accepts "owner/repo", a GitHub URL, or a plain project name - for a name the most-starred match is returned and its namesakes are listed. Hosts that support MCP Apps also get an interactive panel that opens the health score into its parts.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `project` | string | yes | "owner/repo", a GitHub URL, or a project name. |

## `find_alternatives`

Open-source replacements for a commercial product (ChatGPT, Midjourney, GitHub Copilot, Notion, Pinecone, ElevenLabs...) or for another open-source project. Returns our curated comparison when we keep one, each alternative enriched with stars, licence and health score; otherwise the leading open-source projects of the same category. The response says which of the two you got, and license_caveat flags a licence that is missing, not read by GitHub, non-standard or not open source (BSL, Elastic and the like). license is what the repository declares, or our written value when GitHub cannot read the licence file or we do not track the repository; license_note, when present, says which. Archived repositories carry archived: true and come last.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `product` | string | yes | Name of the product or project to replace. |

## `list_models`

Pick an AI model among 340+, proprietary and open-weight. Each has its context window, input and output price per million tokens, modalities, tool-calling support and, where it has been measured, its Epoch Capabilities Index; the batch-API price sits beside the standard one when there is one. Filter by name, provider, maximum price, minimum context, input type or open weights, and sort by measured capability, price or context - e.g. the most capable model under $1 per million output tokens with a 200k context. Hosts that support MCP Apps also get an interactive cost calculator.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | no | Words the model name or id must contain, e.g. "claude", "llama 70b", "gpt-5 mini". |
| `provider` | string | no | Filter by provider, e.g. "OpenAI", "Anthropic", "DeepSeek", "Mistral". |
| `max_price_out` | number | no | Maximum output price, US dollars per million tokens. 0 keeps only models that cost nothing. |
| `min_context` | integer | no | Minimum context window, in tokens. |
| `modality` | string | no | Only models that accept this input type, or that produce it ("image_output", "audio_output", "video_output"). One of: `image`, `audio`, `video`, `file`, `image_output`, `audio_output`, `video_output`. |
| `tool_calling` | boolean | no | true: only models that support tool (function) calling. |
| `open_weights` | boolean | no | true: only open-weight models, whose weights you can download and run yourself; false: only proprietary ones. Open weights is not the same as free to call: most still cost money through a provider. |
| `sort` | string | no | "capability" (default): highest Epoch Capabilities Index first, unmeasured models last. "price": cheapest output first. "context": largest context first. One of: `capability`, `price`, `context`. |
| `limit` | integer | no | How many results to return. Default 10, capped by the caller's allowance: 5 without sign-in, 10 once signed in. |

## `trending_projects`

What is moving in AI right now, among the projects published on GitHub, from our own daily star history. "trending": most stars gained this week. "emerging": young, still little-known repositories with sustained growth - where the finds are. "top_health": the best-maintained projects. Each result shows the stars gained over the last day and the last week.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `kind` | string | no | Which list. Defaults to "trending". One of: `trending`, `emerging`, `top_health`. |
| `limit` | integer | no | How many results to return. Default 10, capped by the caller's allowance: 5 without sign-in, 10 once signed in. |

## `compare_models`

Compare two to five AI models side by side: price, context window and measured capability (Epoch Capabilities Index, LMArena overall, coding and maths ratings), each with its confidence interval. For every pair it says whether the capability difference is statistically established - between close models it usually is not - and it names the models that have no measurement rather than implying a low score. Accepts names ("GPT-5.4 Pro") or ids ("deepseek/deepseek-v4.1-flash"). Hosts that support MCP Apps also get the intervals drawn as bars.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `models` | array | yes | Two to five model names or ids. |

## `model_benchmarks`

Every capability measurement we hold for one model: the Epoch Capabilities Index and the LMArena overall, coding and maths ratings, each with its confidence interval, rank and vote count. These are anchored scales with no true zero: compare ranks and intervals, never ratios. Says which scales are missing instead of implying a zero.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `model` | string | yes | Model name or id. |

## `price_history`

How the price of one model moved over time, from our own daily collection: every recorded change, the first and latest price, the lowest and highest, and the percentage change. Says so plainly when a price never moved instead of dressing it up as a trend.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `model` | string | yes | Model name or id. |
| `days` | integer | no | Only the last N days. Omit for the whole history. |

## `find_mcp_server`

Find a Model Context Protocol server to plug into an MCP client, by what it connects to ("Postgres", "Slack", "browser automation", "Figma") or by name. Covers 1,100+ repositories, both dedicated servers and larger projects that also expose MCP ("kind" says which), ranked by relevance, adoption and maintenance. Each result has stars, licence, health score, category, and whether it is published in the official MCP registry (registry.modelcontextprotocol.io). That registry carries no quality signal, so the health score and the stars are what say whether a server is alive. Registry versions come from a dated snapshot ("registry_snapshot"): read them as "at least this version".

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | What the server should connect to, or its name. |
| `registry_only` | boolean | no | true: only servers published in the official MCP registry. |
| `limit` | integer | no | How many results to return. Default 10, capped by the caller's allowance: 5 without sign-in, 10 once signed in. |

## Result shape

Every tool returns a single text block: a one-line summary, then a JSON object.
Projects carry their olud.ai page URL, so the assistant can cite a source the
reader can check.

A tool that cannot answer returns `isError: true` with a plain-English
explanation rather than a protocol error: the model is meant to read it and
try something else.
