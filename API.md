# API

Public interfaces of Blood Super Skills `0.1.0`: the `bloodlang` CLI and the
local MCP stdio server. Planned hardening for `v0.2.0` is marked **Planned** and
is not claimed as available today.

## 1. CLI (`tools/cli.mjs` / `bloodlang`)

Run directly with `node tools/cli.mjs <command>` or via the installed symlink
`bloodlang`. Zero npm dependencies; Node.js ≥20. Runtime commands do not use
the network except `sync`.

### Current commands

| Command | Arguments / flags | Behavior | Exit codes |
| --- | --- | --- | --- |
| `status` | none | Prints JSON with `skill`, `version`, `bloodLatest`, `generatedAt`, `knowledge` counts, `index` totals and `lockedSources`. | 0; 1 on unexpected error. |
| `search <query...>` | `--scope <s>` (default `all`; valid: `all`, `guide`, `skill`, `compiler`, `ecosystem`, `community`, `pkg`, `security`), `--limit <n>` (default 8; search clamps to 1–50), `--json` (prints a JSON array; present in code, not listed in `--help`). | BM25 search over the bundle; text output shows path, section, score and snippet. | 0 (including no results); 2 for empty query or invalid scope. |
| `guide [topic]` | topic id or `list` (default `list`) | Prints the raw Markdown of an official guide card; `list` prints all 17 registered topics. | 0; 2 for unknown topic. |
| `read <path>` | root-relative path; optional `--max-chars <n>` (positive value truncates output). | Reads a bundled file. Current confinement is lexical: resolved paths outside the package root are rejected (absolute paths inside the package root are accepted). Symlinks are not resolved and there is no read allowlist yet. | 0; 2 for missing path, escape, or missing file; 1 on read error. |
| `route <task...>` | task description words | Prints JSON `{ skill, score, matched }` from `shared/routing.json`. | 0; 2 for empty task. |
| `index [--check]` | `--check` verifies freshness without writing | Builds `knowledge/search-index.json` (or `BLOODLANG_INDEX`) or checks it matches a fresh build. | 0; 1 if stale. |
| `validate` | none | Checks locked snapshots/counts, skill frontmatter and names, routing targets, guide cards and index freshness. | 0 / 1. |
| `eval` | none | Runs 24 routing cases + 20 golden QA questions (44 total); prints pass/fail summary. | 0 if all pass; 1 otherwise. |
| `sync` | none (network) | Fetches registered upstream sources, verifies git blob SHA-1 per file, rewrites lock/manifest/provenance and rebuilds the index. | 0; 1 on error. |
| `mcp` | none | Starts the MCP stdio server (same as `node mcp/server.mjs`). | 0 on clean shutdown. |
| `help`, `--help`, `-h` | none | Prints usage. | 0. |
| unknown command | — | Prints error and usage. | 2. |

### Environment and current limitations

- `BLOODLANG_INDEX` overrides the search index path (used by tests and tooling).
- Unknown flags are currently ignored for most commands; strict flag rejection
  and per-command usage errors are **Planned**.
- `read` currently does not enforce the future allowlist or resolve symlinks with
  `realpath`; both are **Planned** hardening items.
- `search --limit` is clamped by the search layer; `--limit` and `--scope`
  validation happens for scope only (CLI) while strict type/range validation is
  **Planned**.

### Planned CLI commands (v0.2.0, not available in 0.1.0)

| Command | Planned contract |
| --- | --- |
| `monitor [--json] [--fail-on-stale] [--max-age-days N]` | Health checks for bundle/manifest, lock, skills, routing, guides, index freshness and bundle age; exit 0/1. |
| `bench [--json] [--runs N] [--warmup N] [--write-baseline] [--check]` | p50/p95 latency measurements for search, route, index load and MCP message; baseline comparison with `--check`. |
| `trace [runId|--last] [--list] [--json]` | Inspect JSONL traces from `BLOODLANG_OBSERVABILITY_DIR`. |
| `report [--json] [--out <dir>]` | Deterministic `health.json` and `health.md` (no timestamps/host). |
| `pipeline [--steps a,b,c] [--json]` | Fail-fast ordered pipeline (default `monitor,validate,index-check,eval`). |
| `verify [--json] [--source id]` | Full offline provenance verification against `shared/source-lock.json`. |
| `scan [--json] [--strict]` | Untrusted-content/secret scan with `shared/scan-allowlist.json`. |
| `doctor [--json]` | Environment checks: Node ≥20, bundle/index, summarized verify, harness/MCP config detection. |

## 2. MCP server (`mcp/server.mjs`)

- **Transport:** newline-delimited JSON-RPC 2.0 over stdin/stdout (stdio). stdout
  carries protocol frames only; logs go to stderr. Requests are processed
  sequentially. No network or shell tools; local and read-only.
- **Protocol version:** `initialize` echoes the client's `protocolVersion` or
  defaults to `2025-06-18`.
- **Server info:** `{ "name": "bloodlang", "version": "0.1.0" }` (from `package.json`).
- **Methods:** `initialize`, `notifications/initialized`, `notifications/cancelled`,
  `ping`, `tools/list`, `tools/call`. Notifications produce no response.
- **Error codes:** `-32700` parse error, `-32600` invalid request, `-32601`
  method not found, `-32602` invalid params/unknown tool, `-32603` internal error.

### Tools (current 0.1.0)

Tool results use MCP `content: [{ type: "text", text: "<JSON>" }]`.

| Tool | Input schema (declared) | Current behavior and limitations |
| --- | --- | --- |
| `bloodlang_search` | `query` string (required), `scope` enum scopes, `limit` integer 1–50 (default 8), `additionalProperties: false`. | Validates non-empty string query; search clamps limit to 1–50 and invalid scopes fall back to `all` in the search layer (strict `-32602` validation is Planned). Returns `{ query, scope, count, results: [{ path, section, scope, score, snippet }] }`. |
| `bloodlang_read` | `path` string (required), `maxChars` integer 500–60000 (default 24000), `additionalProperties: false`. | Rejects absolute paths; maps `guide/<topic>` alias to the guide card; resolves `realpath` and rejects paths escaping the package root. **Current gap:** no allowlist restricting to knowledge/skills paths, so `shared/`, `tools/`, `package.json` remain readable; strict allowlist and range validation are **Planned**. Returns `{ path, chars, content }`. |
| `bloodlang_guide` | `topic` string (required), `additionalProperties: false`. | `list` or empty returns `{ topics: [{ id, title }] }` for the 17 registered topics; a known topic returns the card as `{ path, chars, content }`; unknown topics attempt forward-compatible lookup of `knowledge/upstream/blood-core/docs/guide/<topic>.md` and return `-32602` if missing. The schema description string still lists the 14 legacy topic names; the handler uses `shared/guide-topics.json` plus forward-compatible lookup. |
| `bloodlang_route` | `task` string (required), `additionalProperties: false`. | Returns `{ skill, score, matched }`. Current validation checks only that `task` is a string (length limits are **Planned**). |
| `bloodlang_status` | no properties, `additionalProperties: false`. | Returns `{ server: { name, version }, bloodLatest, bundleGeneratedAt, counts, index, lockedSources, lockGeneratedAt, guideTopics }`. |

Unknown tools return `-32602`. Strict type/length/range validation for all tools
and consistent `-32602` on parameter errors are **Planned**.

### Planned MCP hardening (v0.2.0, not available in 0.1.0)

- `bloodlang_read` allowlist limited to `knowledge/upstream/`,
  `knowledge/community/`, `knowledge/PROVENANCE.md`, `skills/` and the
  `guide/<topic>` alias; rejects `..`, absolute paths, NUL bytes, directories,
  symlinks escaping the root, `.git`, `shared/`, `tools/`, `tests/`, `docs/`,
  `package.json` and `install.sh` with `-32602`.
- Validation ranges: search query 1–2000 chars, limit integer 1–50, scope enum;
  route task 1–2000 chars; guide topic string ≤64 chars; read maxChars integer
  500–60000.
- Tracing spans for CLI commands and MCP tool calls with redacted arguments (no
  content, raw queries, absolute paths or secrets), without contaminating MCP
  stdout. See [OBSERVABILITY.md](OBSERVABILITY.md).

## 3. Stability

MCP tool names and arguments and CLI command names follow SemVer of the skill
pack: breaking changes require a MAJOR bump. `0.1.0` is the current version;
`0.2.0` is planned and not released. See [RELEASE.md](RELEASE.md) and
[reference/SKILL-VERSIONING.md](reference/SKILL-VERSIONING.md).
