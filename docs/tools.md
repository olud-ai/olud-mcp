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

Search 12,000+ open-source AI projects by name, topic or what they do (e.g. "OCR", "text to speech", "vector database", "local LLM runner"). Returns stars, licence, language, a health score and the project page on olud.ai.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | What to look for: a name, a topic, or a task. |
| `limit` | integer | no | How many results. Without an API key you get 5, whatever you ask for; a free key raises it to 10, paid plans up to 100. |

## `get_project`

Full record for a single project: stars, forks, language, licence, topics, health score with its breakdown, stars gained over the last day and week, and recent releases. Accepts a slug ("ollama-ollama"), an "owner/repo" pair, or a GitHub URL.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `project` | string | yes | Slug, owner/repo, or GitHub URL. |

## `find_alternatives`

Given a commercial product (Midjourney, GitHub Copilot, Notion, Zapier, ChatGPT…), return the open-source alternatives we track, with their licence and repository.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `product` | string | yes | Name of the commercial product. |

## `list_models`

Catalogue of AI models with context window, price per million tokens (input and output), provider, modality and tool-calling support. Filter by provider, by maximum output price, or by minimum context — useful to answer "which model fits this budget and this context length?".

| Parameter | Type | Required | Description |
|---|---|---|---|
| `provider` | string | no | Filter by provider, e.g. "DeepSeek", "Mistral". |
| `max_price_out` | number | no | Maximum output price, $ per million tokens. |
| `min_context` | integer | no | Minimum context window, in tokens. |
| `free_only` | boolean | no | Only models with a free tier. |
| `limit` | integer | no | How many results. Without an API key you get 5, whatever you ask for; a free key raises it to 10, paid plans up to 100. |

## `trending_projects`

Projects currently accelerating. "trending" = strongest recent star growth; "emerging" = healthy but still little-known, which is where the finds are; "top_health" = best maintained. Updated daily.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `kind` | string | no | Which list. Defaults to "trending". One of: `trending`, `emerging`, `top_health`. |
| `limit` | integer | no | How many results. Without an API key you get 5, whatever you ask for; a free key raises it to 10, paid plans up to 100. |

## Result shape

Every tool returns a single text block: a one-line summary, then a JSON object.
The JSON always carries the olud.ai page URL for each project or model, so the
assistant can cite a source the reader can check.

A tool that cannot answer returns `isError: true` with a plain-English
explanation rather than a protocol error — the model is meant to read it and
try something else.
