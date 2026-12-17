# Install

The server is remote. There is nothing to download, nothing to run locally,
and no API key needed to start.

Endpoint: `https://olud.ai/mcp.php` (Streamable HTTP, POST, JSON-RPC 2.0)

## Claude Code

```bash
claude mcp add --transport http olud https://olud.ai/mcp.php
```

## Claude Desktop

Settings -> Connectors -> Add custom connector, then paste the endpoint URL.

## Cursor

`~/.cursor/mcp.json`, or `.cursor/mcp.json` inside a project:

```json
{
  "mcpServers": {
    "olud": {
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

## Windsurf, Zed and other clients

Most clients accept the same shape: a server name, the type `http` (or
`streamable-http`), and the URL. Check your client's own documentation for the
exact file, then use:

```json
{
  "olud": {
    "type": "streamable-http",
    "url": "https://olud.ai/mcp.php"
  }
}
```

## With an API key

A free key raises the limits. Send it as a header:

```
X-Api-Key: your-key
```

Clients that support custom headers can set it in their server configuration.
Get a key at <https://olud.ai/account.html>.

## Checking that it works

Ask your assistant something only this catalogue can answer, for example:

> Which open-source alternatives to Zapier do you find, and what licence is each under?

If the assistant answers with project names, licences and olud.ai links, the
connection is live.
