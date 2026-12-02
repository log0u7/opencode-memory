# Memory Guidelines

opencode-memory: persistent working memory shared by all OpenCode sessions
on this machine (durable entries, session transcripts, search).

## Purpose & Scope

- The store = one durable JSON entry per datable state (`src/lib/`),
  exposed to agents through the tool/RPC surface (`src/plugin-v2.ts`).
- The transcripts = per-session capture files with retention
  (`src/transcripts.ts`, `src/transcript-retention.ts`).
- These instructions apply to every code change in this repository.

## Commands

- `pnpm verify` = the full gate: `biome check .`, both typechecks, vitest
  with the coverage thresholds, build, smoke-dist.
- `pnpm format` = `biome format --write .` (the only formatter).

## Code Style

- `biome check .` must pass with zero errors.
- Comments explain WHY, never restate the code. English only. Never include
  hostnames, real names or session-specific details in committed artifacts.
- The existing comment voice stays. Do not rewrite untouched comments.

## Testing

- Vitest. New code carries its own tests; a bug fix lands with a failing
  regression test first.
- The coverage thresholds in `vitest.config.ts` never move down.
- State-changing paths (supersede, delete, restore, sweep) need their
  edge cases tested: a torn line, a missing file, a concurrent writer.

## Conventions

- One entry = one datable state: a state entry carries a dated marker; an
  updated decision goes through supersede, never an in-place rewrite.
- Schema migrations bump the store's user_version; a migration without the
  bump never executes on existing stores.
- The schema version rides the plugin version: a wire change is a minor
  bump documented in CHANGELOG.md ([Unreleased] first).

## Example

```ts
// Good: the migration gate guards the store version
if (db.user_version < MIGRATION_VERSION) migrate(db);

// Bad: the migration runs on every open
migrate(db);
```
