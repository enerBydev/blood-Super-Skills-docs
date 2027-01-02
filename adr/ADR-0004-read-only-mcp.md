# ADR-0004 — Read-only local MCP server with strict validation and allowlist

## Status

accepted — 2027-01-01 (amended 2027-01-02; implementation completed in 0.2.0, hardened 0.2.1)

## Context

Agents integrate with knowledge through MCP. A remote or writable server would
add authentication, network attack surface and the risk of mutating the
verified bundle or host. Upstream content is untrusted data and must not be able
to trigger execution or expose repository files beyond the knowledge surface.

## Decision

Expose a local stdio MCP server (`mcp/server.mjs`) speaking newline-delimited
JSON-RPC 2.0 with five tools:

- `bloodlang_search` (BM25 query/scope/limit, strict bounds),
- `bloodlang_read` (allowlisted document read with lexical + realpath jail,
  size cap, `guide/<topic>` alias),
- `bloodlang_guide` (official guide card or topic list),
- `bloodlang_route` (deterministic router),
- `bloodlang_status` (bundle/index/lock summary).

The server performs no shell execution, no network access and writes no bundle
files. stdout carries protocol frames only; diagnostics go to stderr. Requests
are processed sequentially. Tool schemas declare `additionalProperties: false`;
unknown arguments return `-32602`. Shared bounds: search query 1–2000, limit
integer 1–50, scope enum; route task 1–2000; guide slug ≤64; read path ≤512;
`maxChars` 500–60000 MCP (CLI 1–60000 with additive truncation notice).
`bloodlang_read` and CLI `read` share `tools/lib.mjs#resolveReadPath`, which
permits only `skills/`, `knowledge/upstream/`, `knowledge/community/`,
`knowledge/PROVENANCE.md` and `guide/<topic>`, checking both the lexical path
and its `realpath` so symlinks cannot escape. Observability tracing creates
redacted traces outside the package and never touches stdout.

## Consequences

- Agents can call the same offline knowledge as the CLI without spawning
  commands or handling files.
- Path escapes, unlisted repository files, malformed JSON-RPC and invalid
  arguments fail with specific JSON-RPC errors (`-32700`, `-32600`, `-32601`,
  `-32602`, `-32603`) and are covered by contract/allowlist tests.
- Protocol stdout purity is enforced by `tools/smoke-mcp.mjs` (every stdout line
  valid JSON-RPC, stderr empty, clean close) and `tests/smoke-mcp.test.mjs`.
- Untrusted-content handling is layered with skill instructions and `scan`; see
  [ADR-0008](ADR-0008-provenance-untrusted-content.md) and
  [ADR-0010](ADR-0010-provenance-scan-file-manifest.md).
- Remote/multi-user MCP is explicitly out of scope.
