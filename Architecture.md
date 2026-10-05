# Architecture

## Request flows

**Store:** `harness → memory_store → salience.score → episodes.insert (+ facts/procedures on kind) → vec insert (best-effort) + working push`

**Recall:** `query → embed → FTS Top-50 ∪ vec Top-50 ∪ procedure triggers → rerank → attach _clock → reinforce + access_log`

```
score = 0.5*vec_sim + 0.3*fts_norm + 0.15*importance + 0.05*recency
vec_sim = clip(1 - cosine_distance, 0, 1)   # sqlite-vec
fts_norm = 1/(1+rank)                        # FTS5 hit order
recency = exp(-0.01 * age_days)
```

**Consolidate (sleep):** `episodes WHERE processed=0 → extract() → store_fact/store_procedure (merge on same key) → mark processed → decay trivia`. Opt-in LLM second pass for rule misses (`AI_MEMORY_LLM=ollama|openai`, importance ≥ 0.4, budget 20/run).

## Storage

Single `memory.db` (WAL). FTS5 for exact match, `sqlite-vec` for fuzzy. Graceful degradation: no vec/model → FTS-only still works.

Tables: `episodes (+FTS)`, `facts (+FTS +vec)`, `procedures (+vec)`, `vec_episodes/vec_facts/vec_procedures`, `working`, `access_log`, `trash`.

- Facts merge per `(entity, key, namespace)` — confidence ratchets `max + 0.05`.
- Procedures dedupe per `(trigger, namespace)` — steps update, `uses + 1`.
- `forget` soft-deletes into `trash` (30d restore, auto-purge). `restore` re-embeds vectors.
- Namespaces isolate projects (`AI_MEMORY_NS` or per-call). Consolidation never leaks across.

## Temporal clock (v0.8.2, adapted from asha-memory)

`src/ai_memory/clock.py` — `InternalClock.now()/humanize()/summarize_hit()`, `today_summary()`, `graph_activity()`.

- Every recall hit carries `_clock`: `added / last_checked / access_count / stale` (stale > 7d).
- `last_checked` is read from `access_log` **before** the current access is logged — otherwise every hit would claim "just now" (asha-memory's `last_accessed_before` pattern).
- Reinforcement: episode/fact `importance +0.05` (cap 1.0), procedure `uses +1`, plus one `access_log` row per hit.
- `memory_temporal` returns `now + today + activity(hours)`.
- `vacuum`/`maintenance` prune `access_log` rows for deleted refs, touches older than 90d, `working` older than 7/30d.
