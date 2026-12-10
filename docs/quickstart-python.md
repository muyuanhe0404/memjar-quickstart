# Memjar quickstart: Python (requests)

Store, search, get and delete agent memories in Memjar (a memory API for AI agents) with plain HTTP and Python `requests`. Memjar has no official SDK yet, and data may be reset, so don't store anything you can't afford to lose.

## Install and configure

```bash
pip install requests
export MEMJAR_BASE_URL="https://memjar.online"
export MEMJAR_API_KEY="mj_live_..."
```

This installs `requests` and sets the base URL and your API key, which you create at https://memjar.online/app/keys.

## Set up the client values

```python
import os
import requests

BASE = os.environ["MEMJAR_BASE_URL"]
H = {"Authorization": f"Bearer {os.environ['MEMJAR_API_KEY']}"}
```

This reads the base URL and key from the environment and builds the `Authorization: Bearer` header that every authenticated call needs.

## Check health

```python
ok = requests.get(f"{BASE}/v1/health", timeout=5).json().get("ok") is True
print("Memjar is up:", ok)
```

This calls `GET /v1/health`, which needs no auth and returns `{"ok": true}`.

## Store a memory

```python
r = requests.post(
    f"{BASE}/v1/memories",
    headers=H,
    json={"content": "User prefers short answers.", "tags": ["preferences"], "agent_id": "my-agent"},
    timeout=10,
)
r.raise_for_status()
memory = r.json()
print(memory["id"], memory["created_at"])
```

This calls `POST /v1/memories` (`content` required, up to 8 KB; `tags` up to 20; `agent_id` optional, default `"default"`) and gets back `201` with the memory object.

## Search (recall) memories

```python
r = requests.get(
    f"{BASE}/v1/memories",
    headers=H,
    params={"q": "short answers", "tag": "preferences", "limit": 10},
    timeout=10,
)
r.raise_for_status()
for m in r.json()["data"]:
    print(m["id"], m["content"], m["tags"])
```

This calls `GET /v1/memories`, which returns `{"data": [...]}` newest first, where every word in `q` must appear (case-insensitive) and `tag`, `agent_id` and `limit` (1–100) are optional filters.

## Get one memory

```python
memory_id = "mem_123"  # use an id returned by create or search
r = requests.get(f"{BASE}/v1/memories/{memory_id}", headers=H, timeout=10)
if r.status_code == 404:
    memory = None
else:
    r.raise_for_status()
    memory = r.json()
print(memory)
```

This calls `GET /v1/memories/{id}` and treats `404` as "memory does not exist".

## Delete a memory

```python
memory_id = "mem_123"  # use an id returned by create or search
r = requests.delete(f"{BASE}/v1/memories/{memory_id}", headers=H, timeout=10)
if r.status_code != 404:
    r.raise_for_status()
    print(r.json())  # {"id": "mem_123", "deleted": true}
```

This calls `DELETE /v1/memories/{id}` and treats `404` as already deleted; there is no update call, so to change a memory you delete it and create a new one.

## Handle errors and retries

```python
import os
import time
import requests

BASE = os.environ["MEMJAR_BASE_URL"]
H = {"Authorization": f"Bearer {os.environ['MEMJAR_API_KEY']}"}


class MemjarError(Exception):
    def __init__(self, status, type_, message, fix):
        super().__init__(f"{status} {type_}: {message} (fix: {fix})")
        self.status, self.type, self.fix = status, type_, fix


def call(method, path, **kwargs):
    delays = [1, 2, 4]
    for attempt in range(len(delays) + 1):
        r = requests.request(method, f"{BASE}{path}", headers=H, timeout=10, **kwargs)
        if r.ok:
            return r.json()
        try:
            e = r.json()["error"]
        except Exception:
            e = {"type": None, "message": r.text, "fix": None}
        # Retry only rate_limited and capacity, with backoff.
        if e.get("type") in ("rate_limited", "capacity") and attempt < len(delays):
            time.sleep(delays[attempt])
            continue
        raise MemjarError(r.status_code, e.get("type"), e.get("message"), e.get("fix"))


try:
    call("POST", "/v1/memories", json={"tags": ["preferences"]})  # missing content
except MemjarError as err:
    print(err.type, "->", err.fix)  # invalid_request -> how to fix the request
```

This wraps every call, reads `{"error": {"type", "message", "fix"}}`, retries only `rate_limited` and `capacity` with 1s/2s/4s backoff, and raises on `invalid_request`, `unauthorized`, `pending_claim`, `not_found` and `quota_exceeded` so you can act on `error.fix`.
