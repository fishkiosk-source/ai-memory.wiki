# ai-memory — Wiki Home

Local-first, brain-inspired memory for coding agents. One SQLite file, hybrid recall, MCP-pluggable. Built for the OpenCode harness.

- **Version:** 0.8.2 — see [[Changelog]]
- **Start here:** [[Architecture]] for design, [[MCP-Tools]] for the API, [[OpenCode-Harness]] for the agent wiring, [[Operations]] for backup/cron, [[Roadmap]] for what's next.
- **Repo:** https://github.com/fishkiosk-source/ai-memory
- **Status:** in daily use. 26 tests pass. `recall@3 = 1.0` on the 8-case eval.

## What it is

| Human system | AI equivalent | Store |
|---|---|---|
| Working memory | Rolling session notes | `working` (readable via `recent`) |
| Hippocampus | Episodic log | `episodes` append-only |
| Neocortex | Distilled facts | `facts` (FTS + vec) |
| Striatum | Reusable procedures | `procedures` (dedupe + vec + `uses`) |
| Amygdala | Salience scorer | `importance 0–1` on every row |
| PFC sleep | Consolidator worker | background distill/dedupe/decay |
| Clock | Temporal context | `_clock` on every hit + `access_log` |

Mental model: **capture cheap → score → consolidate → recall hybrid → forget deliberately.**

## Quickstart

```bash
cd ai-memory
uv sync
AI_MEMORY_EMBED=st uv run pytest -q
uv run ai-memory-mcp
```

```python
from ai_memory.sdk import Memory
m = Memory(db_path="memory.db", embed_provider="st")
m.store("user prefers dark mode", kind="fact", entity="user", key="theme")
print(m.recall("what theme does user like?"))
print(m.temporal())
```
