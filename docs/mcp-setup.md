# Memjar MCP setup

Connect Claude Code, Cursor or VS Code to the Memjar MCP server at `https://memjar.online/mcp` (HTTP transport), which provides the tools `remember(content, tags?)`, `recall(query?, tag?, limit?)` and `forget(id)`.

## Claude Code

```bash
export MEMJAR_API_KEY="mj_live_..."
claude mcp add --transport http memjar https://memjar.online/mcp --header "Authorization: Bearer $MEMJAR_API_KEY"
```

This adds Memjar as an HTTP MCP server and sends your key from `MEMJAR_API_KEY` in the `Authorization: Bearer` header (https://memjar.online/app/connect can also create a key and fill in this command for you).

## Cursor

```json
{
  "mcpServers": {
    "memjar": {
      "url": "https://memjar.online/mcp",
      "headers": {
        "Authorization": "Bearer ${env:MEMJAR_API_KEY}"
      }
    }
  }
}
```

This goes in `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global) and connects to the Memjar HTTP MCP server, reading the key from the `MEMJAR_API_KEY` environment variable.

## VS Code

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "memjar-api-key",
      "description": "Memjar API key (mj_live_...)",
      "password": true
    }
  ],
  "servers": {
    "memjar": {
      "type": "http",
      "url": "https://memjar.online/mcp",
      "headers": {
        "Authorization": "Bearer ${input:memjar-api-key}"
      }
    }
  }
}
```

This goes in `.vscode/mcp.json`, adds Memjar as an HTTP MCP server, and asks for your key once so it isn't stored in the file.

## Example prompt

```text
Remember in Memjar that I prefer short answers.

(later, in a new session)
Check my Memjar: how do I like my answers?
```

This makes the assistant call `remember` and later `recall`; name Memjar in the prompt, because assistants with their own built-in memory may use that instead.
