# ADR-0002 — Zero-dependency shared core for CLI and MCP

## Status

accepted — 2026-12-31 (amended 2027-01-02)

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
- Coverage relies on Node's built-in coverage gate (Node ≥22; CI Node 24;
  thresholds 90/80/92 over 22 instrumented files); no third-party test runner or
  linter is introduced.
- CI avoids `npm ci` (no dependencies); npm is used only for `npm pack`,
  package smoke and dry-run validation.
- Contributors must implement helpers with Node stdlib instead of adding
  dependencies; a needed feature triggers an explicit decision.
