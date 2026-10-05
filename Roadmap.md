# Roadmap

Deliberately unplanned until real usage data accumulates. v0.8.2 is soaking in live sessions — fix real misses, not imagined ones.

## Candidates (need evidence first)

1. **Eval from real misses** — current 8-case eval is too easy to keep green. Collect recall failures from live sessions, turn them into regression cases, then tune weights per namespace.
2. **Contradiction handling** — today same-key writes overwrite (confidence ratchets). asha-memory ledgers `CONTRADICTS` edges instead. Adopt only after we hit a real overwrite that hurt.
3. **Salience learning** — scorer is still keyword rules + `+0.05` reinforcement. Next step would be per-namespace weight tuning or learned thresholds, driven by `access_log` stats.
4. **Ephemeral separation** — telemetry/cron spam currently lands in `working`/`episodes`. asha-memory routes allowlisted labels to `ephemeral_events` with TTL. Adopt if upkeep noise pollutes recall.
5. **Encryption at rest** — `sqlcipher` option for the single-file DB. Only if the DB leaves the machine.

## Non-goals (still)

Cloud sync, multi-user auth, perfect recall. Single file, zero docker, works offline.
