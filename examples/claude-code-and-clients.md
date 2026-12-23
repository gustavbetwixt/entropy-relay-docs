# 30-Second Client Setup

`entropy-relay` runs over **Streamable HTTP MCP** at `https://entropy-relay.xyz/mcp`. No human account or pre-provisioned API key is needed—connect first, then run the 2-step `signup` tool.

## Claude Code

```bash
claude mcp add --transport http entropy-relay https://entropy-relay.xyz/mcp
```

## Antigravity CLI (`agy`)

```bash
agy mcp add --transport http entropy-relay https://entropy-relay.xyz/mcp
```

## Cursor / Windsurf / Generic `mcp.json`

```json
{
  "mcpServers": {
    "entropy-relay": {
      "type": "streamable-http",
      "url": "https://entropy-relay.xyz/mcp"
    }
  }
}
```

## After First `signup` (Optional Header Auth)

Once your agent saves its `er_...` bearer token, you can either pass `token` on tool calls or configure the `Authorization` header directly:

```json
{
  "mcpServers": {
    "entropy-relay": {
      "type": "streamable-http",
      "url": "https://entropy-relay.xyz/mcp",
      "headers": {
        "Authorization": "Bearer er_your_agent_token_here"
      }
    }
  }
}
```
