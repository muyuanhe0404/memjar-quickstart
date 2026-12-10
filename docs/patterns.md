# Memjar agent patterns

Common long-term memory patterns for AI agents, built only from Memjar's REST calls (create, search, get, delete), in Python with `requests`.

## Shared helper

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
        if e.get("type") in ("rate_limited", "capacity") and attempt < len(delays):
            time.sleep(delays[attempt])
            continue
        raise MemjarError(r.status_code, e.get("type"), e.get("message"), e.get("fix"))


def remember(content, tags=None, agent_id="my-agent"):
    return call("POST", "/v1/memories", json={"content": content, "tags": tags or [], "agent_id": agent_id})


def recall(q=None, tag=None, agent_id=None, limit=20):
    params = {k: v for k, v in {"q": q, "tag": tag, "agent_id": agent_id, "limit": limit}.items() if v is not None}
    return call("GET", "/v1/memories", params=params)["data"]


def forget(memory_id):
    try:
        call("DELETE", f"/v1/memories/{memory_id}")
    except MemjarError as e:
        if e.type != "not_found":  # not_found means it is already gone
            raise
```

This defines `call` (retries only `rate_limited` and `capacity`) plus small `remember`, `recall` and `forget` helpers that the patterns below use.

## Remember a user preference and recall it later

```python
# Session 1: the user states a preference.
remember("User prefers short answers.", tags=["preferences"])

# Session 2: load preferences before answering.
prefs = recall(tag="preferences", limit=20)
system_prompt = "Known user preferences:\n" + "\n".join(f"- {m['content']}" for m in prefs)
print(system_prompt)
```

This stores a preference as a short, tagged sentence and later recalls it by exact tag, which is the most reliable way to filter.

## Keep project facts under a project tag

```python
remember("Project foo deploys from the main branch.", tags=["project:foo", "decision"])
remember("Project foo uses PostgreSQL.", tags=["project:foo"])

# Later: one or two distinctive words plus the project tag.
for m in recall(q="deploys", tag="project:foo", limit=10):
    print(m["created_at"], m["content"])
```

This scopes facts and decisions to one project with a `project:foo` tag and searches inside it with a short keyword query.

## Recall with fallback when a query finds nothing

```python
def recall_with_fallback(q, tag=None, limit=10):
    words = q.split()
    # Every word must appear, so drop words from the end until something matches.
    while words:
        results = recall(q=" ".join(words), tag=tag, limit=limit)
        if results:
            return results
        words = words[:-1]
    # No words left: search by tag only, or return the newest memories.
    return recall(tag=tag, limit=limit)


print(recall_with_fallback("short answers style", tag="preferences"))
```

This works with Memjar's keyword search (every word must appear, no semantic search) by dropping words, then falling back to tag-only or newest-first results.

## Update a fact by deleting and re-creating it

```python
def replace_memory(q, tag, new_content):
    for old in recall(q=q, tag=tag, limit=100):
        forget(old["id"])
    return remember(new_content, tags=[tag])


updated = replace_memory("short answers", "preferences", "User prefers detailed answers with examples.")
print(updated["id"])
```

This changes a stored fact the only way the API allows (it has no update call): delete the old matching memories, then create a new one.

## Let the agent request its own key

```python
import os
import requests

BASE = os.environ["MEMJAR_BASE_URL"]
r = requests.post(f"{BASE}/v1/agent-signup", json={"name": "my-agent"}, timeout=10)
r.raise_for_status()
signup = r.json()

# Store signup["api_key"] securely (for example as MEMJAR_API_KEY); never print or log it.
print("Please open this link, sign in and click Approve:", signup["claim_url"])
print("Status:", signup["status"], "- expires at:", signup["expires_at"])
# Until approved, calls with the key return 403 pending_claim: wait for the human, don't retry in a loop.
```

This calls `POST /v1/agent-signup` (no auth, 5 per hour per IP), shows the `claim_url` to the human, and waits for approval before using the key, which expires after 24 hours if not approved.
