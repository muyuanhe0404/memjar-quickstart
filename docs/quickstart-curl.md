# Memjar quickstart: curl

One `curl` command for each Memjar REST endpoint (a memory API for AI agents); data may be reset, so don't store anything you can't afford to lose.

## Configure

```bash
export MEMJAR_BASE_URL="https://memjar.online"
export MEMJAR_API_KEY="mj_live_..."
```

This sets the base URL and your API key, which you create at https://memjar.online/app/keys.

## Health check: GET /v1/health

```bash
curl -sS "$MEMJAR_BASE_URL/v1/health"
```

This checks the service without auth and returns `{"ok": true}`.

## Agent sign-up: POST /v1/agent-signup

```bash
curl -sS -X POST "$MEMJAR_BASE_URL/v1/agent-signup" \
  -H "Content-Type: application/json" \
  -d '{"name": "my-agent"}'
```

This requests a key without auth and returns `201` with `api_key`, `status: "pending"`, `claim_url` and `expires_at`; a human must open `claim_url` and click Approve (until then calls return `403 pending_claim`, the key expires after 24 hours if not approved, and sign-ups are limited to 5 per hour per IP).

## Create a memory: POST /v1/memories

```bash
curl -sS -X POST "$MEMJAR_BASE_URL/v1/memories" \
  -H "Authorization: Bearer $MEMJAR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"content": "User prefers short answers.", "tags": ["preferences"], "agent_id": "my-agent"}'
```

This stores a note (`content` required, up to 8 KB; up to 20 tags of up to 64 characters; optional `agent_id`) and returns `201` with the memory object, including its `id`.

## Search or list memories: GET /v1/memories

```bash
curl -sS -G "$MEMJAR_BASE_URL/v1/memories" \
  -H "Authorization: Bearer $MEMJAR_API_KEY" \
  --data-urlencode "q=short answers" \
  --data-urlencode "tag=preferences" \
  --data-urlencode "limit=10"
```

This returns `200 {"data": [...]}` newest first, where every word in `q` must appear (case-insensitive), `tag` and `agent_id` filter exactly, `limit` is 1–100 (default 20), and leaving out `q` lists the newest memories.

## Get one memory: GET /v1/memories/{id}

```bash
MEMORY_ID="mem_123"  # replace with an id from create or search
curl -sS "$MEMJAR_BASE_URL/v1/memories/$MEMORY_ID" \
  -H "Authorization: Bearer $MEMJAR_API_KEY"
```

This returns `200` with the memory object, or `404 not_found` if it doesn't exist.

## Delete a memory: DELETE /v1/memories/{id}

```bash
MEMORY_ID="mem_123"  # replace with an id from create or search
curl -sS -X DELETE "$MEMJAR_BASE_URL/v1/memories/$MEMORY_ID" \
  -H "Authorization: Bearer $MEMJAR_API_KEY"
```

This returns `200 {"id": "...", "deleted": true}`, or `404 not_found` if the memory was already deleted; there is no update call, so you change a memory by deleting it and creating a new one.

## See an error response

```bash
curl -sS -X POST "$MEMJAR_BASE_URL/v1/memories" \
  -H "Authorization: Bearer $MEMJAR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tags": ["preferences"]}'
```

This sends a request without `content` and returns `400` with `{"error": {"type": "invalid_request", "message": ..., "fix": ...}}`, where `error.fix` says how to correct the request.
