# Install

The server is remote: nothing to download, nothing to run locally, and no
account needed to start.

Endpoint: `https://olud.ai/mcp.php` (Streamable HTTP, POST, JSON-RPC 2.0)

## Claude Code

```bash
claude mcp add --transport http --scope user olud https://olud.ai/mcp.php
```

`--scope user` makes it available in all your projects.

## Claude (web and desktop)

Open the connectors settings, choose **Add custom connector**, and paste the
endpoint.

## Cursor

`~/.cursor/mcp.json`, or `.cursor/mcp.json` inside a project:

```json
{
  "mcpServers": {
    "olud": {
      "type": "http",
      "url": "https://olud.ai/mcp.php"
    }
  }
}
```

## VS Code

`.vscode/mcp.json` inside the workspace:

```json
{
  "servers": {
    "olud": {
      "type": "http",
      "url": "https://olud.ai/mcp.php"
    }
  }
}
```

## Windsurf

In the MCP config file. Windsurf wants `serverUrl`, not `url`:

```json
{
  "mcpServers": {
    "olud": {
      "serverUrl": "https://olud.ai/mcp.php"
    }
  }
}
```

## Zed

In the settings file. Zed calls the object `context_servers`:

```json
{
  "context_servers": {
    "olud": {
      "url": "https://olud.ai/mcp.php"
    }
  }
}
```

## Cline

In `cline_mcp_settings.json`. The `type` is required, in camel case:

```json
{
  "mcpServers": {
    "olud": {
      "type": "streamableHttp",
      "url": "https://olud.ai/mcp.php"
    }
  }
}
```

More clients: <https://olud.ai/docs.html>

## Signing in, or using a key

Both are optional. If your client supports OAuth sign-in, connect with your
olud.ai account. Otherwise, send an API key as a header:

```
X-Api-Key: your-key
```

Keys are at <https://olud.ai/account.html>. What each one allows:
[limits.md](limits.md).

## Checking that it works

Ask your assistant:

> Using olud, what can replace Zapier, and what licence is each one under?

If it answers with project names, licences and olud.ai links, you are connected.
