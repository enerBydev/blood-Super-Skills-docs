# API

Public interfaces of Blood Super Skills `0.2.1`: the `bloodlang` CLI and the
local MCP stdio server. Both share `tools/lib.mjs`, `mcp/search.mjs`,
`mcp/server.mjs` and `shared/` data. Zero npm dependencies; Node.js ≥20.
Runtime commands do not use the network except `sync`.

## 1. CLI (`tools/cli.mjs` / `bloodlang`)

Run directly with `node tools/cli.mjs <command>` or via the installed symlink
`bloodlang`.

### Commands

| Command | Arguments / flags | Behavior | Exit codes |
| --- | --- | --- | --- |
| `status` | none | Prints JSON with `skill`, `version`, `bloodLatest`, `generatedAt`, `knowledge` counts, `index` totals and `lockedSources`. | 0; 1 on unexpected error. |
| `search <query...>` | `--scope <s>` (default `all`; `all`, `guide`, `skill`, `compiler`, `ecosystem`, `community`, `pkg`, `security`), `--limit <n>` (default 8, integer 1–50), `--json`, `--` ends flag parsing. Query 1–2000 chars. | BM25 search; text output shows path, section, score and snippet; `--json` returns an array. | 0 (including no results); 2 for empty/too-long query, invalid scope/limit/flags. |
| `guide [topic]` | topic id or `list` (default `list`); lowercase slug ≤64 chars; no flags. | Prints the raw Markdown of an official guide card; `list` prints all 18 registered topics. | 0; 2 for unknown/invalid topic or extra args. |
| `read <path>` | root-relative path ≤512 chars; optional `--max-chars <n>` integer 1–60000. | Reads an allowlisted document: `skills/`, `knowledge/upstream/`, `knowledge/community/`, `knowledge/PROVENANCE.md`, or `guide/<topic>` alias. Lexical + `realpath` jail; rejects absolute paths, traversal, backslashes, NUL, directories, symlink escapes and non-allowlisted paths (e.g. `shared/`, `tools/`, `tests/`, `docs/`, `package.json`, `install.sh`). `--max-chars` appends `\n…[truncated]` additively beyond the excerpt budget. | 0; 2 for usage/forbidden/missing/not-found; 1 on read error. |
| `route <task...>` | task description words; task ≤2000 chars; no flags. | Prints JSON `{ skill, score, matched }` from `shared/routing.json`; `context_gate` suppresses generic keyword hits for foreign tech stacks without Blood markers. | 0; 2 for empty/too-long task or invalid flags. |
| `index [--check]` | `--check` verifies freshness without writing; `--` ends flags. | Builds `knowledge/search-index.json` (or `BLOODLANG_INDEX`) or checks it matches a fresh build. | 0; 1 if stale/error; 2 usage. |
| `validate` | none | Runs full provenance verification, skill frontmatter, routing targets, guide cards and index freshness. | 0 / 1; 2 usage. |
| `verify [--json] [--source <id>] [--root <dir>]` | `--source` scopes filesystem verification to one source (unknown fails); `--root` fixture root. | Full offline provenance verification against `shared/source-lock.json`: every file git blob SHA-1, missing/extra/modified/symlinks, top-level upstream entries, safe source ids, `_meta` metadata and lock/sources/manifest/counts/`bloodLatest` coherence. | 0 / 1; 2 usage. |
| `scan [--json] [--strict] [--root <dir>]` | `--strict` fails on unresolved findings or stale/invalid allowlist entries. | Scans `knowledge/upstream/` and `knowledge/community/` for injection markers, secrets, control/invisible chars, unexpected binaries/oversized files, symlinks, remote-exec and exfiltration; SHA-pinned allowlist `shared/scan-allowlist.json` (7 benign entries on 526 scanned files). | 0 / 1; 2 usage. |
| `eval [--json] [--check] [--accept --note "..."] [--override --reason "..."] [--holdout] [--root <dir>]` | Flag combinations validated strictly (see below). | Runs golden routing + golden QA and optional holdout; computes pass rates, recall@k and MRR; compares/updates schema 2 baselines. | 0 all cases pass (and `--check` OK or documented override); 1 failing cases or failed check; 2 usage/config write error. |
| `monitor [--json] [--fail-on-stale] [--max-age-days N] [--root <dir>]` | default max age 30 days; non-negative number. | Seven checks: manifest, lock, skills, routing, guides, index freshness, freshness from `generatedAt`. Freshness stale is `warn`; other failures are `fail`. | 0 healthy or warn without `--fail-on-stale`; 1 any `fail` or stale with `--fail-on-stale`; 2 usage. |
| `bench [--json] [--runs N] [--warmup N] [--write-baseline] [--check] [--baseline <path>] [--root <dir>]` | runs 1–10000 (default 5), warmup 0–10000 (default 2). | Measures p50/p95 for `search`, `route`, `index_load`, `mcp_message`; writes `shared/bench-baseline.json` or checks against its budgets (up to 3 attempts taking best p95). | 0; 1 baseline/regression failure; 2 usage. |
| `trace [runId \| --last] [--list] [--json]` | `--list` cannot combine with runId/`--last`; `--last` cannot combine with runId; runId regex `[A-Za-z0-9][A-Za-z0-9._-]{0,127}`. | Inspects runs from `$BLOODLANG_OBSERVABILITY_DIR/traces` and `metrics/`; validates span records and skips malformed lines with warnings. | 0 (including empty `--list` with `no traces`); 1 trace not found / no trace for `--last` / read error; 2 usage. |
| `report [--json] [--out <dir>] [--root <dir>]` | default out directory `<root>/reports`; max age 30 days. | Aggregates monitor, eval, provenance counts and five-pillar coverage into deterministic `health.json` and `health.md` (no timestamps/host data). | 0 for `ok` or `warn`; 1 for `fail`; 2 usage. |
| `pipeline [--steps a,b,c] [--json] [--root <dir>]` | steps from available registry; default `monitor,validate,index-check,eval`. | Runs ordered steps with fail-fast, tracing and parent/child run lineage. | 0; 1 step failure; 2 usage/unknown step. |
| `doctor [--json] [--root <dir>]` | deterministic JSON, no timestamps or absolute HOME. | Reports Node ≥20, bundle (SKILL.md validation, ≥6 skills, frontmatter name/description), index freshness, provenance summary, docs submodules, HOME harness MCP config detection (opencode/claude/codex/cursor incl. JSONC), MCP tool surface. Missing harness configs never fail core checks. | 0 when core checks OK; 1 core failure; 2 usage. |
| `sync` | accepts no flags or positional args (network). | Fetches registered upstream sources (core Blood releases only for `_meta/releases.json` and `bloodLatest`), verifies git blob SHA-1 per file, rewrites lock/manifest/provenance, rebuilds the index and runs `tools/sync-heal.mjs` to re-pin/remove existing allowlist entries without allowing new findings. | 0; 1 on error; 2 usage. |
| `mcp` | accepts no flags or positional args. | Starts the MCP stdio server (same as `node mcp/server.mjs`). | 0 on clean shutdown; 1 fatal. |
| `sync-heal` (script) | `node tools/sync-heal.mjs [--root <dir>] [--dry-run] [--json]` (not a CLI subcommand). | Re-pins existing `(path, rule)` allowlist entries to current blob SHA, removes entries whose finding disappeared, never adds new allowlist entries; unresolved new findings fail strict scan. | 0 healed/reported; 1 invalid allowlist or scan errors; 2 usage. |
| `help`, `--help`, `-h` | accept no arguments or flags. | Prints usage. | 0; 2 on args. |
| unknown command | — | Prints error and usage. | 2. |

### Option parsing rules

- Flags use `--name` or `--name=value`; `--` ends flag parsing and treats the
  rest as positional. Unknown single-dash (`-x`) and double-dash (`--x`)
  flags are usage errors (exit 2).
- `help`/`--help`/`-h`, `sync` and `mcp` reject any flag or argument.
- `monitor`, `bench`, `report`, `pipeline`, `eval`, `verify`, `scan` and
  `doctor` also accept `--root <dir>` to inspect a fixture bundle.

### Eval flag rules

- `--accept` cannot combine with `--check` or `--override`; requires a
  non-empty `--note "..."` (max 500 chars) and refuses failing cases.
- `--holdout` includes `evals/holdout.json` when present and is skipped with a
  note when absent; with `--accept` it also writes `evals/baseline-holdout.json`
  when holdout ran.
- `--override` requires `--check` and a meaningful `--reason "..."` (4–500
  chars); it only documents metric/case regressions on a valid baseline and
  never masks missing/corrupt baselines or failing cases.
- `--accept --json` flushes the full JSON report before exiting (no pipe
  truncation).

### Shared bounds

| Surface | Bound |
| --- | --- |
| Search query | 1..2000 chars (CLI and MCP) |
| Search scope | enum `all`, `guide`, `skill`, `compiler`, `ecosystem`, `community`, `pkg`, `security` |
| Search limit | integer 1..50 (default 8) |
| Route task | 1..2000 chars |
| Guide topic | lowercase slug `[a-z0-9][a-z0-9-]{0,63}`, max 64 chars |
| Read path | non-empty string ≤512 chars |
| Read `maxChars` | CLI `--max-chars` integer 1..60000; MCP `maxChars` integer 500..60000 (default 24000); truncation notice appended additively |
| Read allowlist | `skills/`, `knowledge/upstream/`, `knowledge/community/`, `knowledge/PROVENANCE.md`, `guide/<topic>` |

### Environment

- `BLOODLANG_INDEX` overrides the search index path (tests/tooling).
- `BLOODLANG_OBSERVABILITY_DIR` overrides the observability output directory
  (default `os.tmpdir()/bloodlang-observability`). CLI commands write
  `traces/<runId>.jsonl` and `metrics/<runId>.json` there; failures never break
  CLI/MCP behavior.
- `HOME`, `XDG_CONFIG_HOME`, `BLOODLANG_BIN_DIR` are respected by
  `install.sh`, `tools/register-mcp.mjs` and `doctor`.

## 2. MCP server (`mcp/server.mjs`)

- **Transport:** newline-delimited JSON-RPC 2.0 over stdin/stdout (stdio). stdout
  carries protocol frames only (strictly asserted by `tools/smoke-mcp.mjs`);
  logs go to stderr. Requests are queued and processed sequentially. No network
  or shell tools; local and read-only.
- **Protocol version:** `initialize` echoes the client's `protocolVersion` or
  defaults to `2025-06-18`.
- **Server info:** `{ "name": "bloodlang", "version": "0.2.1" }` (read from `package.json`).
- **Methods:** `initialize`, `notifications/initialized`, `notifications/cancelled`,
  `ping`, `tools/list`, `tools/call`.
- **Notifications:** requests without an `id` never produce a response. An
  id-bearing `notifications/initialized` or `notifications/cancelled` returns
  `result: {}`.
- **Error codes:** `-32700` parse error, `-32600` invalid request, `-32601`
  method not found, `-32602` invalid params/unknown tool/unknown argument,
  `-32603` internal error.

### Tools

Tool results use MCP `content: [{ type: "text", text: "<JSON>" }]`. All schemas
declare `additionalProperties: false` and unknown arguments return `-32602`.

| Tool | Input schema | Behavior / output |
| --- | --- | --- |
| `bloodlang_search` | `query` string required (1..2000), `scope` enum scopes, `limit` integer 1–50 (default 8). | Strict validation (`-32602` on invalid scope/limit/types/unknown args). Returns `{ query, scope, count, results: [{ path, section, scope, score, snippet }] }`. |
| `bloodlang_read` | `path` string required (≤512), `maxChars` integer 500–60000 (default 24000). | Allowlist + lexical/realpath jail; maps `guide/<topic>` alias; rejects disallowed paths, absolute paths, traversal, backslash, NUL, directories, symlink escapes with `-32602`. Returns `{ path, chars, content }`; truncation notice `\n\n…[truncated at N chars; narrow with bloodlang_search or read with a larger maxChars]` appended additively. |
| `bloodlang_guide` | `topic` string required (≤64 chars). | `list` returns `{ topics: [{ id, title }] }` for the 18 registered topics; a known topic returns `{ path, chars, content }` for its guide card; hyphen-normalized matching and forward-compatible lookup of new cards; unknown returns `-32602`. Schema description is generated from `shared/guide-topics.json`. |
| `bloodlang_route` | `task` string required (1..2000). | Returns `{ skill, score, matched }` from `shared/routing.json` (with `context_gate` for foreign tech stacks without Blood markers). |
| `bloodlang_status` | no properties. | Returns `{ server: { name, version }, bloodLatest, bundleGeneratedAt, counts, index, lockedSources, lockGeneratedAt, guideTopics }`. |

### Tracing

Every MCP `tools/call` (except internal bench calls with tracing disabled)
creates a run `tool.<name>` with a span `tool.<name>`, service
`bloodlang-mcp`, redacted arguments (only schema-allowed keys; `scope` enum kept,
all other strings replaced by non-reversible markers, unknown keys counted in
`__redactedKeys`), `resultChars` counter, and sanitized errors that scrub raw
argument strings. MCP stdout is not affected by tracing.

## 3. Stability

MCP tool names/arguments and CLI command names follow SemVer of the skill pack:
breaking changes require a MAJOR bump. `0.2.1` is the current version (released 2027-01-02: tag/release `v0.2.1` on `3c4bcec`, run `53292697572`; `0.2.0` historical). See
[RELEASE.md](RELEASE.md) and [reference/SKILL-VERSIONING.md](reference/SKILL-VERSIONING.md).
