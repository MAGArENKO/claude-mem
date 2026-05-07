# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

Claude-mem is a Claude Code plugin providing persistent memory across sessions. It captures tool usage via hooks, compresses observations using the Claude Agent SDK, stores them in SQLite + Chroma, and injects relevant context into future sessions.

## Build Commands

```bash
npm run build              # Build only (esbuild bundles src/ → plugin/scripts/*.cjs)
npm run build-and-sync     # Build + sync to installed plugin + restart worker (dev cycle)
npm run sync-marketplace   # Sync plugin/ to ~/.claude/plugins/marketplaces/thedotmack/
bun test                   # Run all tests
bun test tests/sqlite/     # Run a specific test directory
bun test tests/sqlite/observations.test.ts  # Run a single test file
npm run worker:logs        # View today's worker logs
npm run worker:restart     # Restart running worker daemon
npm run queue              # Check pending observation queue
```

The `npm run build` script (`scripts/build-hooks.js`) uses esbuild to bundle three entry points into `plugin/scripts/`:
- `worker-service.cjs` — the Express daemon and CLI entrypoint (shebang: `#!/usr/bin/env bun`)
- `mcp-server.cjs` — MCP protocol server (shebang: `#!/usr/bin/env node`)
- `context-generator.cjs` — standalone context injection utility

All three externalize `bun:sqlite` since that's a Bun built-in. The React viewer is built separately by `scripts/build-viewer.js`.

## Architecture

### Hook Lifecycle

Five hooks fire in sequence during a Claude Code session:

```
Setup → SessionStart → UserPromptSubmit → PostToolUse → Stop
```

Configured in `plugin/hooks/hooks.json`. Each hook invokes `worker-service.cjs` in two steps:
1. `start` — ensure the daemon is running
2. `hook <platform> <event>` — dispatch the hook with stdin JSON

The `bun-runner.js` wrapper ensures hooks always run under Bun.

### CLI Pipeline (`src/cli/`)

The `hook-command.ts` entrypoint processes each hook event:
1. Reads JSON from stdin via `stdin-reader.ts`
2. Selects a **platform adapter** (`src/cli/adapters/`) — normalizes input from Claude Code or Cursor into a common format
3. Selects an **event handler** (`src/cli/handlers/`) — one handler per event type: `context`, `session-init`, `observation`, `summarize`, `file-edit`, `user-message`
4. Formats output via the adapter and writes JSON to stdout
5. Exits with `HOOK_EXIT_CODES` (0=success, 1=non-blocking error, 2=blocking error)

### Worker Service (`src/services/worker-service.ts`)

A persistent Express daemon on port 37777 (configurable via `CLAUDE_MEM_WORKER_PORT`). It runs as a Bun process and is spawned/managed automatically by hooks. It is also the CLI entrypoint for `start|stop|restart|status|hook` subcommands.

Internally organized into sub-modules:
- `src/services/infrastructure/` — `ProcessManager`, `HealthMonitor`, `GracefulShutdown`
- `src/services/server/` — Express setup, middleware, error handling
- `src/services/worker/http/routes/` — route handlers: `SessionRoutes`, `SearchRoutes`, `DataRoutes`, `ViewerRoutes`, `SettingsRoutes`, `LogsRoutes`
- `src/services/worker/agents/` — shared `ResponseProcessor`, `ObservationBroadcaster`, SSE broadcasting
- `src/services/worker/search/` — `SearchOrchestrator` with strategies: `SQLiteSearchStrategy`, `ChromaSearchStrategy`, `HybridSearchStrategy`
- `src/services/integrations/` — Cursor IDE integration

### AI Processing Pipeline

When a PostToolUse hook fires, the worker queues a session for processing. `SDKAgent` (or `GeminiAgent`/`OpenRouterAgent`) runs a Claude subprocess via `@anthropic-ai/claude-agent-sdk`:

1. Prompts are built from `src/sdk/prompts.ts`
2. Agent responses are parsed by `src/sdk/parser.ts` — looks for XML `<observation>` and `<summary>` blocks
3. `ResponseProcessor` atomically stores parsed data to SQLite, syncs to Chroma, and broadcasts via SSE

The memory agent is observer-only — all tools are disallowed to prevent infinite loops.

### Database (`src/services/sqlite/`)

Uses **`bun:sqlite`** (not better-sqlite3). `ClaudeMemDatabase` is the single entry point. Pass `:memory:` for tests.

Modules: `Sessions`, `Observations`, `Summaries`, `Prompts`, `SessionSearch`, `PendingMessageStore`, `Timeline`. Migrations run automatically on startup.

Key paths (from `src/shared/paths.ts`):
- DB: `~/.claude-mem/claude-mem.db`
- Data dir: `~/.claude-mem/` (configurable via `CLAUDE_MEM_DATA_DIR`)
- Settings: `~/.claude-mem/settings.json`
- Observer sessions: `~/.claude-mem/observer-sessions/`

### Settings System

All configuration lives in `SettingsDefaultsManager` (`src/shared/SettingsDefaultsManager.ts`). It reads `~/.claude-mem/settings.json` and falls back to defaults. Supports multiple AI providers: `claude` (default, via Agent SDK CLI), `gemini`, `openrouter`.

### Privacy Tags

`<private>content</private>` in any hook input strips that content before it reaches the worker or database. Stripping happens in the hook layer via `src/utils/tag-stripping.ts`.

## Key Conventions

**Source vs. plugin separation**: All source TypeScript lives in `src/`. The `plugin/` directory contains only built artifacts and static assets — never edit `plugin/scripts/*.cjs` directly.

**ESM/CJS duality**: Source files are ESM (`.js` imports). The esbuild output is CJS (`.cjs`) because hooks run under both Node and Bun. `src/shared/paths.ts` handles `__dirname` for both runtimes.

**Exit code discipline**: Hooks must use `HOOK_EXIT_CODES` from `src/shared/hook-constants.ts`. Worker errors exit 0 to prevent Windows Terminal tab accumulation — log the error but don't surface it as a hook failure.

**Tests use in-memory SQLite**: Always construct `new ClaudeMemDatabase(':memory:')` in `beforeEach` and `.db.close()` in `afterEach`. Tests use `bun:test`.

**Observation XML format**: Agents emit structured XML that `parser.ts` extracts:
```xml
<observation>
  <type>discovery|learned|completed|investigated|next_steps</type>
  <title>...</title>
  <facts><fact>...</fact></facts>
  <concepts><concept>...</concept></concepts>
  <files_read><file>...</file></files_read>
  <files_modified><file>...</file></files_modified>
</observation>
```

**Changelog**: Never edit `CHANGELOG.md` — it is auto-generated by `scripts/generate-changelog.js`.

## File Locations

| Location | Purpose |
|---|---|
| `src/` | All TypeScript source |
| `plugin/` | Built plugin (deployed to `~/.claude/plugins/marketplaces/thedotmack/`) |
| `plugin/hooks/hooks.json` | Hook configuration |
| `plugin/modes/` | Claude Code mode definitions (JSON) |
| `docs/public/` | Mintlify docs source (MDX) — auto-deploys on push to main |
| `scripts/` | Dev utilities (build, publish, translate, debug) |
| `tests/` | Bun test suites, mirroring `src/` structure |

## Requirements

- **Bun** ≥1.0 (auto-installed if missing)
- **Node.js** ≥18 (for MCP server and some hooks)
- **uv** (auto-installed; provides Python runtime for Chroma)
