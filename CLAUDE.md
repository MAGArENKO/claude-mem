# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

Claude-mem is a Claude Code plugin that provides persistent memory across sessions. It works by intercepting Claude Code lifecycle hooks, sending tool usage to a background worker that uses the Claude Agent SDK to extract structured observations, and injecting relevant context into future sessions via the `UserPromptSubmit` hook.

## Build & Development Commands

```bash
npm run build-and-sync        # Full cycle: build → sync to ~/.claude/plugins → restart worker
npm run build                 # Build only (esbuild bundles src/ → plugin/scripts/*.cjs + React viewer)
npm run sync-marketplace      # Rsync plugin/ to installed location (skips if installed plugin is on beta branch)
npm run sync-marketplace:force # Force rsync even on beta branch

# Worker management (runs at ~/.claude/plugins/marketplaces/thedotmack/)
npm run worker:start
npm run worker:restart
npm run worker:stop
npm run worker:status
npm run worker:logs           # Today's log file
npm run worker:tail           # Tail today's log file

# Tests
npm test                      # All tests (bun test)
bun test tests/sqlite/        # SQLite layer only
bun test tests/worker/agents/ # Agent processing only
bun test tests/worker/search/ # Search only
bun test tests/context/       # Context generation only
bun test tests/infrastructure/ # Process management only
bun test tests/server/        # HTTP server only
bun test <path-to-test-file>  # Single test file

# Queue management
npm run queue                 # Inspect pending queue
npm run queue:process         # Process pending items
npm run queue:clear           # Clear failed items

# Cursor IDE integration
npm run cursor:install
npm run cursor:status
```

## Architecture

### Hook → Worker → Database Data Flow

The system has a strict one-way pipeline:

1. **Claude Code fires a lifecycle hook** (SessionStart, UserPromptSubmit, PostToolUse, Stop)
2. **Hook handlers** (`src/cli/handlers/`) normalize stdin input via platform adapters (`src/cli/adapters/`), then HTTP POST to the worker at `127.0.0.1:37777`
3. **Worker HTTP routes** (`src/services/worker/http/routes/`) receive the request and dispatch to domain services
4. **SDK Agent** (`src/services/worker/SDKAgent.ts`) spawns a separate Claude subprocess via `@anthropic-ai/claude-agent-sdk` to extract observations from tool usage. Gemini and OpenRouter are alternative providers in `GeminiAgent.ts` and `OpenRouterAgent.ts`
5. **SQLite** (`src/services/sqlite/`) persists everything at `~/.claude-mem/claude-mem.db` using `bun:sqlite`
6. **ChromaSync** (`src/services/sync/ChromaSync.ts`) optionally syncs to a vector DB for semantic search
7. **Context injection**: On the next `SessionStart`, the context generator (`src/services/context/`) queries SQLite/Chroma and injects a `<claude-mem-context>` block into Claude's system prompt

### Worker Service Architecture

`src/services/worker-service.ts` is a slim CLI orchestrator (~300 lines). It handles `start|stop|restart|status|hook|cursor|--daemon` subcommands and delegates to:

- `src/services/server/` — Express app setup, middleware, error handling
- `src/services/infrastructure/` — `ProcessManager.ts` (PID files, spawn), `HealthMonitor.ts` (port/version checks), `GracefulShutdown.ts`
- `src/services/integrations/` — Cursor IDE hook installer
- `src/services/worker/` — All business logic: routes, agents, search, session management

The worker is a **daemon** that runs continuously. Hooks start it if not already running (`ensureWorkerRunning` in `src/shared/worker-utils.ts`). On worker restart, active SDK sessions are lost; the system never resumes an SDK session after a worker restart (see `SDKAgent.ts` comments on `memorySessionId` vs `contentSessionId`).

### Hook Command Routing

All hooks go through a single CLI entry point: `worker-service.cjs hook <platform> <event>`. The platform (currently `claude-code`) determines the adapter, and the event (`context`, `session-init`, `observation`, `summarize`) selects the handler. This maps to `plugin/hooks/hooks.json` which defines the actual Claude Code hook configuration.

### Build Output

`npm run build` (esbuild via `scripts/build-hooks.js`) produces:
- `plugin/scripts/worker-service.cjs` — The main daemon + hook CLI, runs under Bun
- `plugin/scripts/mcp-server.cjs` — MCP server for search access
- `plugin/scripts/context-generator.cjs` — Standalone context renderer
- `plugin/ui/viewer.html` — Bundled React viewer (from `src/ui/viewer/`)

All CJS bundles use `#!/usr/bin/env bun` and are minified. `bun:sqlite` is externalized (Bun built-in, not bundled).

### SDK Agent Sessions

The memory agent is **observer only** — it is spawned with all tools disallowed (`Bash`, `Read`, `Write`, `Edit`, etc.) to prevent infinite loops. It receives tool usage from the user's actual Claude Code session and outputs XML blocks (`<observation>...</observation>`) that the parser in `src/sdk/parser.ts` extracts and stores.

Agent providers are selected via `CLAUDE_MEM_PROVIDER` setting: `claude` (default, uses CLI subscription), `gemini` (uses `CLAUDE_MEM_GEMINI_API_KEY`), or `openrouter` (uses `CLAUDE_MEM_OPENROUTER_API_KEY`).

### Mode System

Observation types and agent prompts are configurable via **mode profiles** in `plugin/modes/*.json`. The default mode is `code`. Modes support inheritance via `--` separator (e.g. `code--ja` inherits from `code` with Japanese prompts). The active mode is set via `CLAUDE_MEM_MODE` in settings. `ModeManager` is a singleton loaded once per worker process.

### Search Architecture

Search uses a strategy pattern (`src/services/worker/search/strategies/`):
- `SQLiteSearchStrategy` — Full-text search (FTS5) via `bun:sqlite`
- `ChromaSearchStrategy` — Pure semantic vector search
- `HybridSearchStrategy` — SQLite metadata filter + Chroma semantic ranking, intersection of results

`SearchManager` picks the appropriate strategy based on query parameters and Chroma availability.

### Privacy & Tag Stripping

Two XML tags are stripped **at the hook layer** before any data reaches the worker:
- `<claude-mem-context>...</claude-mem-context>` — Auto-injected context (prevents recursive storage)
- `<private>...</private>` — User-controlled privacy

See `src/utils/tag-stripping.ts`. The MAX_TAG_COUNT guard (100 tags) protects against ReDoS.

## Key File Locations

| What | Where |
|------|-------|
| Source | `src/` |
| Built plugin | `plugin/` |
| Installed plugin | `~/.claude/plugins/marketplaces/thedotmack/` |
| Database | `~/.claude-mem/claude-mem.db` |
| Settings | `~/.claude-mem/settings.json` |
| Logs | `~/.claude-mem/logs/worker-YYYY-MM-DD.log` |
| Chroma data | `~/.claude-mem/chroma/` |
| Mode profiles | `plugin/modes/*.json` |
| Hook config | `plugin/hooks/hooks.json` |

## Settings

All settings live in `~/.claude-mem/settings.json`, auto-created with defaults from `SettingsDefaultsManager` (`src/shared/SettingsDefaultsManager.ts`). Settings are read at runtime (not build time) — change them without rebuilding. Key settings: `CLAUDE_MEM_MODEL`, `CLAUDE_MEM_PROVIDER`, `CLAUDE_MEM_WORKER_PORT` (default 37777), `CLAUDE_MEM_DATA_DIR`, `CLAUDE_MEM_MODE`, `CLAUDE_MEM_LOG_LEVEL`.

## Exit Codes

Per Claude Code's hook contract (`src/shared/hook-constants.ts`):
- **0**: Success
- **1**: Non-blocking error (stderr logged, session continues)
- **2**: Blocking error (stderr shown to user, may inject into context)
- **3**: User-message only (used by Cursor platform adapter)

Hook errors generally exit 0 (not 1 or 2) to avoid Windows Terminal tab accumulation on repeated failures.

## Important Constraints

- **Never edit `CHANGELOG.md`** — it is auto-generated by `npm run changelog:generate`
- **`bun:sqlite` is Bun-only** — all database code must run under Bun, not Node.js
- **Do not import `logger` in `SettingsDefaultsManager`** — circular dependency (logger depends on SettingsDefaultsManager for initialization)
- `sync-marketplace` will refuse to rsync if the installed plugin is on a non-`main` git branch (beta protection); use `--force` to override
- Worker restart clears all in-memory SDK sessions; the `memorySessionId` on `ActiveSession` must not be used to resume after a worker restart
