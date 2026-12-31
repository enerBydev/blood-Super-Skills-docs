# ADR-0002 — Zero-dependency shared core for CLI and MCP

## Status

accepted — 2026-12-31

## Context

The skill must install and run on air-gapped machines and inside many agent
harnesses without a package install step, native modules or supply-chain risk.
CLI and MCP must expose the same retrieval, routing, guide and status behavior
without duplicating logic.

## Decision

Use only Node.js ≥20 built-in modules (ESM) for runtime, CLI, MCP, ingest,
scripts and tests (`node:test`). There are no `dependencies` or
`devDependencies` in `package.json`. Shared logic lives in one core:
`tools/lib.mjs` (paths, JSON, walk, tokenizer, frontmatter), `mcp/search.mjs`
(BM25 search), `mcp/build-index.mjs` (index builder), `mcp/server.mjs`
(routing and JSON-RPC server) and `tools/cli.mjs` (CLI front-end). The MCP
server imports the same functions the CLI uses.

## Consequences

- Installation is git/symlink/tarball based; no `npm install` is required.
- The docs audit, install script and smoke test are also zero-dependency.
- Coverage relies on Node's built-in coverage (Node ≥22 in CI); no third-party
  test runner or linter is introduced.
- CI must avoid `npm ci`; if npm is used for packaging it is only
  `npm pack --dry-run`/smoke.
- Contributors must implement helpers with Node stdlib instead of adding
  dependencies; a needed feature triggers an explicit decision.
