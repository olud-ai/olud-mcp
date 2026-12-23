# Raw JSON-RPC

For clients that are not MCP-aware, or to test the endpoint by hand.

The server speaks JSON-RPC 2.0 over HTTP POST. It does not open an SSE stream
on GET, and JSON-RPC batching is not supported (it was removed from the
protocol in revision 2025-06-18).

## Handshake

```bash
curl -s -X POST https://olud.ai/mcp.php \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "capabilities": {},
      "clientInfo": {"name": "my-client", "version": "1.0"}
    }
  }'
```

## Listing the tools

```bash
curl -s -X POST https://olud.ai/mcp.php \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

Neither of the two calls above is counted against any quota.

## Calling a tool

```bash
curl -s -X POST https://olud.ai/mcp.php \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "find_alternatives",
      "arguments": {"product": "Notion"}
    }
  }'
```

With a key:

```bash
  -H 'X-Api-Key: your-key'
```

## Rate-limit headers

An authorised tool call returns:

```
X-RateLimit-Limit: 500
X-RateLimit-Remaining: 499
```
