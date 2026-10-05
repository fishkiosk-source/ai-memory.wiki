# Changelog

- **v0.8.3** — Procedures-0 fix: miners for `Fixed X with Y`, `Next:/Remaining:` follow-ups, `gotcha … so run Y`, imperative sequences; explicit `proc: trigger -> steps` capture (`/remember`, `store`, extract); `consolidate --reprocess` backfill; word-boundary trigger fix. Prod backfill 0 → 7 procedures. 29 tests.
- **v0.8.2** — Temporal clock (adapted from asha-memory): `_clock` on every hit (`added/last_checked/access_count/stale`), `access_log` with pre-bump read, `memory_temporal` + `temporal` CLI, vacuum/maintenance prune. 26 tests.
- **v0.8.1** — Procedures fix (broad extractors, dedupe, `vec_procedures`, `uses` boost), recall reinforcement loop, `working` readable via `recent()` + stats + prune. 22 tests.
- **v0.8** — Safety net: soft-delete `trash` + 30d restore, `backup --keep N`, daily cron.
- **v0.7** — OpenCode plugin: briefing hook, per-prompt recall, auto-capture, `/remember` etc.
- **v0.6** — Opt-in LLM distillation hook + `maintenance`.
- **v0.5** — HTTP transport: `ai-memory-serve`, Bearer auth, LAN guard.
- **v0.4.1** — MCP hardening: thread-safe SDK, global plug, skill, seeded profile.
- **v0.3** — Consolidator v1: regex extractors, merge-on-key, decay + vacuum.
- **v0.2** — Hybrid recall: `sqlite-vec` + FTS5 + rerank, 8-case eval `recall@3 = 1.0`.
- **v0.1** — Core: `store/recall/forget`, SDK, FTS + hash fallback, offline tests.
