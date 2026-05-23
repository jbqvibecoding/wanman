# CLAUDE.md

Guidance for AI assistants (Claude Code, etc.) working in this repository.

## What this project is

**wanman** is an open-source, local-mode **agent matrix framework**: a runtime,
CLI, and SDK for coordinating multiple autonomous Claude Code or Codex agents
working on a shared codebase. A supervisor process spawns agents as CLI
subprocesses, isolates each in its own worktree and `$HOME`, and coordinates
their messages, tasks, context, and artifacts over a JSON-RPC 2.0 protocol.

The name nods to the Japanese "one-man" train (ワンマン): one operator runs the
whole system.

## Repository layout

pnpm + Turbo monorepo. Source is TypeScript; packages import each other's `src`
directly via `workspace:*`.

```
package.json            # root scripts (turbo wrappers), engines, packageManager
pnpm-workspace.yaml     # packages/*
turbo.json              # task graph (build/dev/typecheck/test/clean)
tsconfig.base.json      # shared strict TS config
vitest.workspace.ts     # vitest workspace
packages/
  core/                 # @wanman/core   — types, JSON-RPC protocol, registry, shared skills
  runtime/              # @wanman/runtime — supervisor, agent lifecycle, SQLite stores, adapters
  cli/                  # @wanman/cli     — `wanman` CLI (thin JSON-RPC client) + embeddable SDK
  host-sdk/             # @wanman/host-sdk — SDK for embedding wanman in host tools
docs/                   # quickstart, architecture
CONTRIBUTING.md         # conventions, commit style, testing policy
```

### Package dependency graph

```
cli  →  core, runtime, host-sdk
runtime  →  core   (+ better-sqlite3, ws; optional @sandbank.dev/db9)
host-sdk →  core
core     →  (no runtime deps — pure types/protocol)
```

- **`@wanman/core`** — Zero-runtime-dependency type library. Subpath exports:
  `./types`, `./protocol`, `./registry`. Also ships built-in agent skills under
  `packages/core/skills/` (e.g. `wanman-cli`, `artifact-naming`,
  `cross-validation`). Consumers import the TS source directly.
- **`@wanman/runtime`** — The engine. Key modules in `src/`: `supervisor.ts`
  (main coordinator, ~2k LOC), `agent-process.ts` (spawns claude/codex
  subprocesses), `claude-adapter.ts` / `codex-adapter.ts`, the SQLite-backed
  stores (`message-store.ts`, `context-store.ts`, `task-pool.ts`,
  `initiative-board.ts`, `change-capsule-pool.ts`), `skill-manager.ts`,
  `auth-manager.ts`, `http-server.ts`. Entrypoint: `src/entrypoint.ts`.
- **`@wanman/cli`** — `wanman` binary; one file per command in
  `src/commands/` (send, recv, agents, context, escalate, task, initiative,
  capsule, artifact, hypothesis, run, watch, skill:check, takeover). Router in
  `src/index.ts`. Bundled with esbuild via `build.mjs`.
- **`@wanman/host-sdk`** — Factories (`createWanmanHostSdk`,
  `createEnvBackedWanmanHostSdk`) and run-spec types for embedding wanman.

## Commands

Toolchain: **pnpm 9.15.0** (pinned in `packageManager`; use corepack), **Node
>=20**. Run from the repo root unless noted.

```bash
pnpm install              # install all workspace deps
pnpm build                # turbo build (topological; outputs dist/**)
pnpm dev                  # turbo dev — watch mode (persistent)
pnpm typecheck            # tsc --noEmit across all packages
pnpm test                 # vitest run across all packages (depends on ^build)
pnpm clean                # turbo clean + remove node_modules
```

Per-package work uses `--filter`:

```bash
pnpm --filter @wanman/runtime test
pnpm --filter @wanman/cli build
pnpm --filter @wanman/cli standalone        # single-file CLI → dist/wanman.mjs
pnpm --filter @wanman/core typecheck
```

Coverage:

```bash
pnpm exec vitest run --coverage --coverage.reporter=text-summary
```

Turbo task deps (`turbo.json`): `build` and `typecheck` depend on the same
task in upstream packages (`^`); `test` depends on `^build`, so build before
running tests across packages.

## Conventions

- **TypeScript + ESM only.** Every package is `"type": "module"`. Target
  ES2022, `moduleResolution: bundler`.
- **Strict TS** (`tsconfig.base.json`): `strict`, `strictNullChecks`,
  `noUncheckedIndexedAccess`, `isolatedModules`, `verbatimModuleSyntax`. No
  `any` without a comment explaining why.
- **Style:** 2-space indent, single quotes, semicolons. Prefer named exports;
  reserve default exports for entrypoints. Keep functions small and
  intention-revealing. Match the surrounding package's existing patterns.
- **Tests:** Vitest. Unit tests are `*.test.ts`; integration tests that spawn
  real subprocesses use the `*.run.test.ts` suffix. New features and bug fixes
  must ship with tests (TDD encouraged). Target ~90%+ line coverage. If
  something is genuinely untestable (real API key, TTY), note it in the PR.
- No ESLint/Prettier/Biome config — style is maintained by convention and
  review. Always run `pnpm typecheck` before pushing.

## Architecture notes for changes

- **Agents** (`@wanman/core` types) have a `lifecycle`: `24/7` (continuous
  respawn loop), `on-demand` (stateless, triggered by message/cron/steer), or
  `idle_cached` (preserves Claude `session_id` via `claude --resume`;
  Claude-only). `runtime` is `claude` (default) or `codex`.
- **Messages** carry a `priority` of `steer` (interrupts current work) or
  `normal`. The async message bus is the backbone of agent coordination.
- **Work tracking** has three tiers: `Task` (atomic), `Initiative`
  (long-running), `ChangeCapsule` (PR-sized, tied to a git branch).
- The **JSON-RPC protocol** is the contract between CLI and supervisor. Method
  names and error codes live in `packages/core/src/protocol.ts` (`RPC_METHODS`,
  custom errors `-32000` AGENT_NOT_FOUND, `-32001` AGENT_NOT_RUNNING). The
  supervisor serves these over an HTTP endpoint (default port 3120). When you
  add a method, update the protocol constants in `core`, the supervisor handler
  in `runtime`, and the CLI command in `cli`.
- **Persistence** is SQLite via `better-sqlite3`. Each store owns its schema.
- **Skills** are discovered from `~/.claude/skills/` and `packages/core/skills/`,
  snapshotted, and injected into the agent preamble.
- Agents run **isolated**: per-agent `$HOME` and a per-agent git worktree.
  Never mutate the user's dirty checkout directly.

## Git & contribution workflow

- **Active branch: `claude/claude-md-docs-AKkVA`.** Develop, commit, and push
  here. Create it locally if missing. Never push to another branch without
  explicit permission. Do **not** open a PR unless explicitly asked.
- **Commit messages** follow lightweight conventional commits:
  `<type>(<scope>): <imperative summary>`. Types: `feat`, `fix`, `refactor`,
  `test`, `docs`, `chore`. Scope is the package/area (`cli`, `runtime`, `core`,
  `host-sdk`, `skills`). Keep the summary under ~72 chars. Examples:
  - `fix(runtime): make skill-snapshots path configurable`
  - `feat(core): add hypothesis tracking to protocol`
- **CI** (`.github/workflows/ci.yml`) runs on push/PR to `main`: pnpm install
  `--frozen-lockfile`, then `pnpm typecheck`, then `pnpm test` on Node 20. Match
  this locally before pushing.
- License: Apache-2.0.
