# MCP Tools

MCP server `ai-memory` (stdio local, streamable HTTP for LAN). All tools mirror `Memory` SDK methods.

| Tool | What |
|---|---|
| `memory_store(text, kind, entity, key, importance, namespace, session_id)` | Store episode/fact/procedure. Prefix text with `proc: trigger -> steps` to force procedure capture. Returns id. |
| `memory_recall(query, k, namespace)` | Hybrid recall. Hits carry `score` + `_clock`. Reinforces + logs access. |
| `memory_recent(limit, namespace)` | Last N `working` notes (session context). |
| `memory_temporal(hours)` | `now` + `today` summary + sliding-window `activity`. |
| `memory_forget(ref_id, query)` | Soft-delete into `trash`. Returns rows moved. |
| `memory_restore(ref_id, query)` | Undo a forget within 30d. Re-embeds vectors. |
| `memory_consolidate(limit, vacuum, llm, reprocess)` | Distill episodes into facts/procedures. `llm=ollama|openai` opt-in. `reprocess=true` backfills already-processed episodes after extractor changes. |
| `memory_vacuum(older_than_days)` | Trivia + trash + working + access-log prune. |
| `memory_export(path)` / `memory_import(path)` | JSONL dump/load, vectors recomputed. |
| `memory_stats()` | Counts + embedder + vec coverage. |
| `memory_maintenance()` | Integrity, orphan purge, FTS optimize, VACUUM. |

`mcp.json`:

```json
{ "mcpServers": { "ai-memory": {
  "command": "uv",
  "args": ["--directory", "/home/llm/ai-memory", "run", "ai-memory-mcp"],
  "env": {"AI_MEMORY_EMBED": "st", "AI_MEMORY_DB": "/home/llm/ai-memory/memory.db"}
} } }
```

Notes: ST embedder cold start ~30s → MCP `startup: 60000`. `check_same_thread=False` + `RLock` (FastMCP worker threads). LAN serve requires Bearer token (`ai-memory-serve --host 0.0.0.0`, `AI_MEMORY_TOKEN`); loopback may use `--no-auth`.
