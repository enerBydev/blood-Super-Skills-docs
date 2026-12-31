# ADR-0004 — Read-only local MCP server

## Status

accepted — 2026-12-31

## Context

Agents integrate with knowledge through MCP. A remote or writable server would
add authentication, network attack surface and the risk of mutating the
verified bundle or host. Upstream content is untrusted data and must not be able
to trigger execution.

## Decision

Expose a local stdio MCP server (`mcp/server.mjs`) speaking newline-delimited
JSON-RPC 2.0 with five tools:

- `bloodlang_search` (BM25 query/scope/limit),
- `bloodlang_read` (read a bundle document by root-relative path, realpath
  confinement, size cap, `guide/<topic>` alias),
- `bloodlang_guide` (official guide card or topic list),
- `bloodlang_route` (deterministic router),
- `bloodlang_status` (bundle/index/lock summary).

The server performs no shell execution, no file writes and no network access.
stdout carries protocol frames only; diagnostics go to stderr. Requests are
processed sequentially. Tool schemas declare additionalProperties: false.

## Consequences

- Agents can call the same offline knowledge as the CLI without spawning
  commands or handling files.
- Security depends on path confinement and strict input validation. Current
  0.1.0 implementation has a realpath jail in MCP and a lexical jail in CLI, but
  no read allowlist yet; a strict allowlist (`knowledge/upstream/`,
  `knowledge/community/`, `knowledge/PROVENANCE.md`, `skills/`,
  `guide/<topic>`) and strict argument validation are planned hardening.
- Protocol stdout purity is a design requirement (`serve()` writes only
  JSON-RPC frames and diagnostics go to stderr). A strict stdout-purity
  assertion/test is planned; the current `tools/smoke-mcp.mjs` only checks the
  five response ids and ignores stray lines, and unit tests call
  `handleMessage` in-process.
- Untrusted-content handling beyond read-only MCP/path confinement (explicit
  skill instructions and content scanning) is not implemented in 0.1.0; see
  [ADR-0008](ADR-0008-provenance-untrusted-content.md).
- Remote/multi-user MCP is explicitly out of scope.
