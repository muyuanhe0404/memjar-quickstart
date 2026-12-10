# Memjar Quickstart

> **Status:** Memjar is an independent experimental project. It is free while the experiment runs. There is no uptime promise (no SLA), data may be reset, and there is no paid plan. Don't store anything you can't afford to lose.

Memjar is a **memory API for AI agents**. It works like a notebook that you and your AI share. You write short notes in the web app at https://memjar.online/app. You can type a line, add tags, search, edit and delete. AI assistants and agents read and add to the same notes, either through the MCP server at `https://memjar.online/mcp` (tools: `remember`, `recall`, `forget`) or through a plain REST API. Each note shows who wrote it: "you", or the name of the key the AI used.

It is built for developers who make AI agents (Claude, OpenAI, LangChain, custom loops) and want long-term memory without running a vector database.

- **Plain keyword + tag search, no embeddings.** Every query word must appear (case-insensitive). Results are predictable and explainable, and there is nothing to tune.
- **One endpoint family, four calls.** An agent can learn the whole API from one page.
- **Every error says how to fix it.** Errors include an `error.fix` field, so coding agents can correct themselves.
- **Agents can request their own key.** A human approves it with one click.

## 1. Get a key

Sign up at https://memjar.online/signup with an email and password. No card is needed. Then create a key at https://memjar.online/app/keys. The key is shown only once and looks like `mj_live_...`.

## 2. Connect Claude Code (MCP)

```bash
claude mcp add --transport http memjar https://memjar.online/mcp --header "Authorization: Bearer <KEY>"
```

For other MCP apps, add an HTTP MCP server with the URL `https://memjar.online/mcp` and the same `Authorization` header. The page https://memjar.online/app/connect creates a key and fills in the command for you.

Refer to Memjar by name in your instructions, for example: "Remember in Memjar that I prefer short answers" and later "Check my Memjar: how do I like my answers?" Assistants that have their own built-in memory may use that instead if you don't name Memjar.

## 3. Use the REST API

```bash
export MEMJAR_BASE_URL=https://memjar.online
export MEMJAR_API_KEY=mj_live_...

# Save a memory -> 201 with the memory object
curl -X POST "$MEMJAR_BASE_URL/v1/memories" \
  -H "Authorization: Bearer $MEMJAR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"content": "User prefers short answers", "tags": ["preference"]}'

# Search (all words must appear), newest first -> 200 {"data": [...]}
curl "$MEMJAR_BASE_URL/v1/memories?q=short+answers&tag=preference&limit=20" \
  -H "Authorization: Bearer $MEMJAR_API_KEY"

# Get or delete one memory by id
curl "$MEMJAR_BASE_URL/v1/memories/mem_..." -H "Authorization: Bearer $MEMJAR_API_KEY"
curl -X DELETE "$MEMJAR_BASE_URL/v1/memories/mem_..." -H "Authorization: Bearer $MEMJAR_API_KEY"
```

A memory object looks like this: `{"id": "mem_...", "content": str, "tags": [str], "agent_id": str, "created_at": ISO-8601 UTC}`. Memories are private to the account that owns the key.

## 4. Let an agent sign itself up

```bash
curl -X POST https://memjar.online/v1/agent-signup \
  -H "Content-Type: application/json" -d '{"name": "my-agent"}'
```

The response is `201` with `api_key`, `status: "pending"` and a `claim_url`. The agent shows `claim_url` to the human, who signs in and clicks Approve. Until then, every call with the key returns `403 pending_claim`. Keys that aren't approved expire after 24 hours.

## Errors

Errors look like `{"error": {"type", "message", "fix"}}`. The types are `unauthorized` (401), `pending_claim` (403), `invalid_request` (400), `not_found` (404), `rate_limited` / `quota_exceeded` (429) and `capacity` (503).

## Free limits (per account)

- 10,000 memories
- 100,000 requests per month
- 10 API keys
- 10 requests per second per key
- 8 KB per note
- Up to 20 tags per memory

## What Memjar does not offer

Memjar has no vector or semantic search, no automatic memory extraction, no self-hosted edition, no official SDK yet, no SLA, and no paid plans.

## Links

- Website: https://memjar.online
- Quickstart: https://memjar.online/docs/quickstart
- API docs: https://memjar.online/docs/api
- llms.txt: https://memjar.online/llms.txt
