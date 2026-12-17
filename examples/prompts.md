# Example questions

Each of these routes to one tool. They are written the way a person actually
asks, not the way an API is called.

## Finding a tool for a job — `search_open_source_ai`

> I need to run OCR on scanned invoices, locally. What open-source options are there?

> What are people using for local LLM inference on a laptop?

> Find me an open-source vector database with a permissive licence.

## Judging one project — `get_project`

> Is Ollama actively maintained? How many stars has it gained this week?

> Give me the full record for open-webui/open-webui: licence, language, health.

> What are the recent releases of langflow?

## Replacing a paid product — `find_alternatives`

> What are the open-source alternatives to Notion?

> I want to stop paying for GitHub Copilot. What can I self-host instead?

> Open-source alternatives to Zapier, with their licences.

## Choosing a model on price — `list_models`

> Which models give me at least a 200k context window for under $1 per million
> output tokens?

> List the models with a free tier that support tool calling.

> What does DeepSeek charge per million tokens, input and output?

## Seeing what is moving — `trending_projects`

> What open-source AI projects are accelerating right now?

> Show me well-maintained projects that are still little known.

> Which projects have the best maintenance health scores?

## Combining tools

The useful answers usually chain two calls:

> Find open-source alternatives to Midjourney, then tell me which one is the
> best maintained.

> Which cheap model has a big context window — and is there an open-source
> project that can serve it locally?
