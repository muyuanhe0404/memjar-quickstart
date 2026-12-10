# Memjar quickstart: TypeScript (fetch)

Store, search, get and delete agent memories in Memjar (a memory API for AI agents) with the built-in `fetch` of Node.js 18+; Memjar has no official SDK yet, and data may be reset.

## Configure and run

```bash
export MEMJAR_BASE_URL="https://memjar.online"
export MEMJAR_API_KEY="mj_live_..."
npx tsx quickstart.mts
```

This sets the base URL and your API key (create one at https://memjar.online/app/keys) and runs the snippets below saved together as an ES module file `quickstart.mts`.

## Set up the client values

```typescript
const BASE = process.env.MEMJAR_BASE_URL;
const KEY = process.env.MEMJAR_API_KEY;
if (!BASE || !KEY) throw new Error("Set MEMJAR_BASE_URL and MEMJAR_API_KEY");

const headers = {
  Authorization: `Bearer ${KEY}`,
  "Content-Type": "application/json",
};

interface Memory {
  id: string;
  content: string;
  tags: string[];
  agent_id: string;
  created_at: string;
}
```

This reads the base URL and key from the environment, builds the `Authorization: Bearer` header, and types the memory object.

## Check health

```typescript
const health = (await (await fetch(`${BASE}/v1/health`)).json()) as { ok: boolean };
console.log("Memjar is up:", health.ok === true);
```

This calls `GET /v1/health`, which needs no auth and returns `{"ok": true}`.

## Store a memory

```typescript
const createRes = await fetch(`${BASE}/v1/memories`, {
  method: "POST",
  headers,
  body: JSON.stringify({
    content: "User prefers short answers.",
    tags: ["preferences"],
    agent_id: "my-agent",
  }),
});
if (!createRes.ok) throw new Error(`Memjar ${createRes.status}: ${await createRes.text()}`);
const memory = (await createRes.json()) as Memory;
console.log(memory.id, memory.created_at);
```

This calls `POST /v1/memories` (`content` required, up to 8 KB; `tags` up to 20; `agent_id` optional, default `"default"`) and gets back `201` with the memory object.

## Search (recall) memories

```typescript
const params = new URLSearchParams({ q: "short answers", tag: "preferences", limit: "10" });
const searchRes = await fetch(`${BASE}/v1/memories?${params}`, { headers });
if (!searchRes.ok) throw new Error(`Memjar ${searchRes.status}: ${await searchRes.text()}`);
const { data } = (await searchRes.json()) as { data: Memory[] };
for (const m of data) console.log(m.id, m.content, m.tags);
```

This calls `GET /v1/memories`, which returns `{"data": [...]}` newest first, where every word in `q` must appear (case-insensitive) and `tag`, `agent_id` and `limit` (1–100) are optional filters.

## Get one memory

```typescript
const getRes = await fetch(`${BASE}/v1/memories/${memory.id}`, { headers });
let found: Memory | null = null;
if (getRes.status !== 404) {
  if (!getRes.ok) throw new Error(`Memjar ${getRes.status}: ${await getRes.text()}`);
  found = (await getRes.json()) as Memory;
}
console.log(found);
```

This calls `GET /v1/memories/{id}` and treats `404` as "memory does not exist".

## Delete a memory

```typescript
const delRes = await fetch(`${BASE}/v1/memories/${memory.id}`, { method: "DELETE", headers });
if (delRes.status !== 404) {
  if (!delRes.ok) throw new Error(`Memjar ${delRes.status}: ${await delRes.text()}`);
  console.log(await delRes.json()); // { id: "mem_...", deleted: true }
}
```

This calls `DELETE /v1/memories/{id}` and treats `404` as already deleted; there is no update call, so to change a memory you delete it and create a new one.

## Handle errors and retries

```typescript
interface MemjarErrorBody {
  type: string | null;
  message: string;
  fix: string | null;
}

class MemjarError extends Error {
  constructor(
    public status: number,
    public type: string | null,
    message: string,
    public fix: string | null,
  ) {
    super(`${status} ${type}: ${message} (fix: ${fix})`);
  }
}

async function memjar<T>(path: string, init: RequestInit = {}): Promise<T> {
  const delays = [1000, 2000, 4000];
  for (let attempt = 0; ; attempt++) {
    const res = await fetch(`${BASE}${path}`, { ...init, headers });
    if (res.ok) return (await res.json()) as T;
    const text = await res.text();
    let err: MemjarErrorBody;
    try {
      err = (JSON.parse(text) as { error: MemjarErrorBody }).error;
    } catch {
      err = { type: null, message: text, fix: null };
    }
    // Retry only rate_limited and capacity, with backoff.
    if ((err.type === "rate_limited" || err.type === "capacity") && attempt < delays.length) {
      await new Promise((resolve) => setTimeout(resolve, delays[attempt]));
      continue;
    }
    throw new MemjarError(res.status, err.type, err.message, err.fix);
  }
}

try {
  await memjar<Memory>("/v1/memories", {
    method: "POST",
    body: JSON.stringify({ tags: ["preferences"] }), // missing content
  });
} catch (e) {
  if (e instanceof MemjarError) console.log(e.type, "->", e.fix); // invalid_request -> how to fix
  else throw e;
}
```

This wraps every call, reads `{"error": {"type", "message", "fix"}}`, retries only `rate_limited` and `capacity` with 1s/2s/4s backoff, and throws on `invalid_request`, `unauthorized`, `pending_claim`, `not_found` and `quota_exceeded` so you can act on `error.fix`.
