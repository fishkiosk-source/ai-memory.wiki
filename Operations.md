# Operations

## Scheduled upkeep (cron)

| When | What |
|---|---|
| Daily 02:00 | `ai-memory backup --keep 14` |
| Every 30min | `ai-memory-consolidate --limit 50` |
| Sundays 03:00 | `ai-memory maintenance` |

## CLI

```bash
uv run ai-memory export -o backup.jsonl
uv run ai-memory import -i backup.jsonl
uv run ai-memory backup --keep 14
uv run ai-memory recall "what did we decide?" -k 5 --namespace myproject
uv run ai-memory recent -n 5
uv run ai-memory temporal --hours 24
uv run ai-memory consolidate --limit 50
uv run ai-memory maintenance
```

## Safety net

- `forget` never hard-deletes: rows move to `trash`, unrecallable immediately, restorable 30d, auto-purged after.
- Timestamped `.bak` copies beside `memory.db`, pruned to newest 14.
- `maintenance` reports `integrity / orphans_removed / bytes_reclaimed`.

## Embedders (`AI_MEMORY_EMBED`)

`hash` (built-in, offline) | `st` / `sentence-transformers` (default, quality) | `ollama` (nomic-embed-text via `ollama serve`).
