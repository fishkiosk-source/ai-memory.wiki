# OpenCode Harness

Global plugin `ai-memory` at `~/.config/opencode/plugins/ai-memory` (trace: `/tmp/ai-memory-hook.log`).

- **First model call:** project-scoped briefing (profile + decisions + procedures for the namespace derived from cwd) + usage rules.
- **Every prompt:** task-relevant recall prepended (`[Relevant memory ns=...]`).
- **Idle/compact:** auto-store episode (90s debounce) + throttled consolidate (1× per 10min per namespace).
- **Commands:** `/remember <text>` (`proc: trigger -> steps` saves a procedure), `/recall <query>`, `/forget <text>`, `/stats`, `/consolidate`.

Gotchas learned the hard way:

- `uv add` locks the project — quick checks with system `python3 + PYTHONPATH=src`.
- ST cold start is slow — MCP startup timeout 60s; `mcp list` may show pending ~30s after config change.
- FastMCP uses worker threads — SDK is `RLock`-guarded; `sqlite3.Connection` has no `__dict__`, vec state lives in a module registry.
- Plugin needs local `npm install @opencode/plugin` or it fails to load silently.

Related harness pieces (same machine, separate from memory): Telegram relay daemon (pair+prompt+poll into a live session), `opencode-upkeep` cron (session DB backup + hook-log trim), scoped passwordless sudo via user-run bootstrap.
