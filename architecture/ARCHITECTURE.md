# Architecture — BloodLang SuperSkill

This document describes the architecture of Blood Super Skills `0.1.0`
(current) and marks the planned extensions for `v0.2.0`. Decision records are
indexed in [adr/README.md](../adr/README.md); requirements are in
[REQUIREMENTS.md](../REQUIREMENTS.md), the public interface in [API.md](../API.md),
provenance in [PROVENANCE.md](../PROVENANCE.md) and observability in
[OBSERVABILITY.md](../OBSERVABILITY.md).

## Goals and constraints

1. **Universal:** Agent Skills standard (`SKILL.md` + frontmatter) plus MCP, so
   the same knowledge works in OpenCode, Claude Code, Codex, Cursor and generic
   agents. See [ADR-0001](../adr/ADR-0001-router-and-domain-skills.md).
2. **Deterministic:** no LLM summarization at install/runtime; identical inputs
   produce identical index bytes; every upstream file is content-verified. See
   [ADR-0003](../adr/ADR-0003-deterministic-lexical-retrieval.md).
3. **Fast and light:** zero npm dependencies, Node.js ≥20 stdlib only; the
   current bundle is 491 files / 4,562,846 bytes (~4.35 MiB) of Markdown/JSON and
   the index is a single JSON file loaded on demand per search/tool call (480
   documents, 2523 sections, 30161 terms; caching is planned — see Performance
   notes). Search is in-memory BM25 over ~2.5k sections. See
   [ADR-0002](../adr/ADR-0002-zero-dependency-shared-core.md).
4. **Offline-first:** all retrieval works without network or a Blood toolchain.
   Network is only used by `sync` (CI or explicit user action).
5. **Living:** upstream changes flow through a scheduled CI job that opens a
   reviewable PR; the bundle never mutates itself at runtime.
6. **Read-only local tooling:** the MCP server never writes, executes shell
   commands or opens network connections. See
   [ADR-0004](../adr/ADR-0004-read-only-mcp.md).
7. **Federated docs:** product documentation is public in `docs/public`
   (HTTPS submodule) and program documentation is private in `docs/internal`
   (SSH submodule). See
   [ADR-0005](../adr/ADR-0005-docs-federation-submodules.md).

## Layers

```
┌──────────────────────────────────────────────────────────────────────┐
│ Agents: OpenCode · Claude Code · Codex · Cursor · CLI humans        │
└───────┬───────────────────────────────────────────┬──────────────────┘
        │ Agent Skills (SKILL.md)                    │ MCP stdio JSON-RPC
        ▼                                           ▼
 skills/bloodlang* (router + 5 domains)      mcp/server.mjs (5 tools)
        │                                           │
        └───────────────────┬───────────────────────┘
                            ▼
                   tools/cli.mjs (bloodlang)
     status · search · guide · read · route · index · validate · eval
     sync · mcp · help                      [planned: monitor/bench/trace/
                            │                report/pipeline/verify/scan/doctor]
        ┌───────────────────┴───────────────────┐
        ▼                                       ▼
 mcp/search.mjs (BM25)                  tools/ingest.mjs
 knowledge/search-index.json            GitHub trees+raw, SHA-1 verify
        │                                       │
        ▼                                       ▼
 knowledge/upstream/<src>/…             shared/sources.json (39 registered,
 knowledge/community/…                  16 ingested)
 knowledge/_meta/*.json                 shared/source-lock.json (16 locked)
 knowledge/manifest.json                knowledge/PROVENANCE.md
 knowledge/PROVENANCE.md
```

Planned observability (not present in 0.1.0) adds
`tools/lib/observability.mjs` (run/span, JSONL traces, metrics, redaction and
an injectable clock) shared by CLI and MCP, writing traces outside the package
by default (`BLOODLANG_OBSERVABILITY_DIR`, default
`os.tmpdir()/bloodlang-observability`). See [OBSERVABILITY.md](../OBSERVABILITY.md).

## Data flow

### Sync (write path, network)

1. Read `shared/sources.json` (39 sources; 16 ingested).
2. For each ingested GitHub source: one `git/trees/<branch>?recursive=1` call;
   select Markdown by prefix rules plus all files under `skills/blood/` and any
   `llms*.txt`.
3. Download selected blobs from `raw.githubusercontent.com` with bounded
   concurrency (8), retry/backoff, and verify each against the tree entry's
   **git blob SHA-1** (`sha1("blob <n>\0" + bytes)`).
4. Clear and rebuild `knowledge/upstream/<id>/` per source; a verification
   failure aborts the sync before lock/manifest writes. Record tree SHA,
   per-file SHA, byte counts and fetch time in `shared/source-lock.json`.
5. Fetch releases + security advisories into `knowledge/_meta/`.
6. Write `knowledge/manifest.json` and regenerate `knowledge/PROVENANCE.md`.
7. Rebuild `knowledge/search-index.json`.

The bundle is deterministic for a given tree SHA; the index carries no
timestamps. Future offline verification (`bloodlang verify`) and content scan
(`bloodlang scan`) are planned; see [PROVENANCE.md](../PROVENANCE.md).

### Retrieval (read path, offline)

- `mcp/build-index.mjs` splits Markdown on H1–H3 headings, tokenizes with a
  light English/Spanish-safe stemmer and stopword list, and builds a BM25
  inverted index (`k1=1.2, b=0.75`). Sections and terms are sorted, so output is
  deterministic.
- `mcp/search.mjs` scores query terms with IDF and length normalization, applies
  an optional scope prefix filter (`all`, `guide`, `skill`, `compiler`,
  `ecosystem`, `community`, `pkg`, `security`), and returns
  path/section/scope/score/snippet sorted by score then path/section.
- `mcp/server.mjs` exposes the same functions over newline-delimited JSON-RPC
  2.0 (protocol version `2025-06-18`, echoing the client version). stdout
  carries protocol frames only; logs go to stderr.

### Documentation federation

```
blood-Super-Skills (main repo)
├── docs/README.md                 federation guide, classification, audit rules
├── docs/public  (submodule, HTTPS) → public product docs + FILE-MANIFEST.md
└── docs/internal (submodule, SSH)  → private program docs + FILE-MANIFEST.md
```

- Public docs describe **how the product works** (requirements, architecture,
  API, testing, observability, harnesses, provenance, release, guides,
  reference, ADRs). Internal docs describe **how the program is run, measured or
  evaluated** (phases, issue catalog, quality gates, operations, risk register,
  decision log, evaluation log). When in doubt, classify as internal.
- Each docs repository inventories every file in its own `FILE-MANIFEST.md`;
  manifest updates are committed in that docs repo, not in the superproject.
- Relative Markdown links must resolve within the same docs repo; links never
  cross between public and internal repositories. Placeholder markers and
  secret-like values are forbidden in public docs.
- The superproject pins each docs repo by exact commit through its gitlink.
  Update order: merge docs change in its repo, check out the exact commit in the
  submodule, commit the updated gitlink, run the audit. Never rely on
  `git submodule update --remote` in automation.
- `scripts/audit-docs.mjs` (zero-dep) validates `.gitmodules` URLs (public
  HTTPS, internal SSH, no extra sections), required files, 100% manifest
  coverage, relative links, symlinks and prose placeholder markers. It supports
  public-only mode (CI without private access) and `--require-internal`.

## Invariants

1. `knowledge/upstream/` is generated by `sync`; never hand-edit it.
2. Every ingested blob matches its GitHub git blob SHA-1; the check is never
   weakened.
3. The BM25 index rebuild is byte-identical to the committed sections; no
   timestamps inside indexed sections.
4. Every source is registered in `shared/sources.json`; every locked file is
   listed in `shared/source-lock.json`.
5. All version carriers (`VERSION`, `package.json`,
   `.claude-plugin/plugin.json`, `knowledge/manifest.json`) report the same
   version (`0.1.0` currently; `0.2.0` only at release).
6. MCP stdout is protocol-only by design (`serve()` writes only JSON-RPC frames; logs go to stderr); a strict stdout-purity assertion in tests is planned (the current smoke checks response ids only).
7. The MCP server is read-only and confined to the package root; planned read
   allowlist restricts it further to knowledge/skills paths.
8. Public docs never reference internal program paths, credentials or secrets;
   the public docs manifest covers 100% of its files.
9. Critical warnings (Blood pre-alpha, crypto/TLS unaudited, ownership checker
   gaps, no external PRs to `anomalyco/blood`) remain present in user-facing
   docs and skills.
10. No npm dependencies are added to runtime, build or test.

## MCP tools

| Tool | Purpose |
| --- | --- |
| `bloodlang_search` | BM25 search with optional `scope` and `limit` (1–50). |
| `bloodlang_read` | Read a bundle document by root-relative path; realpath jail prevents escape; size cap. Planned: strict allowlist. |
| `bloodlang_guide` | Return one of the 17 official `blood guide` cards, or the topic list; forward-compatible lookup for new topics. |
| `bloodlang_route` | Deterministic keyword router (`shared/routing.json`) → skill name + matched terms. |
| `bloodlang_status` | Pinned Blood release, counts, index stats, lock time and guide topics. |

Tool schemas, outputs and current validation gaps are documented in
[API.md](../API.md).

## Skill topology

One router (`bloodlang`) + five domain skills (`bloodlang-language`,
`bloodlang-cli`, `bloodlang-compiler`, `bloodlang-verify`,
`bloodlang-ecosystem`), plus a Spanish router (`SKILL.es.md`). Skills contain
**procedures and maps**, not copied upstream content; canonical text stays in
`knowledge/upstream/` to avoid drift. The router and MCP `route` tool share
`shared/routing.json`, so human and agent routing agree and are covered by
`evals/routing.json` (24 cases). See
[ADR-0001](../adr/ADR-0001-router-and-domain-skills.md).

## Security model

- The MCP server is read-only and confined to the skill root (`realpath` prefix
  check); no shell execution, no network tools, no write operations.
- Current gap (documented in [API.md](../API.md)): `bloodlang_read` allows any
  path under the package root and CLI `read` uses only a lexical jail. A strict
  allowlist (`knowledge/upstream/`, `knowledge/community/`,
  `knowledge/PROVENANCE.md`, `skills/`, `guide/<topic>`) and realpath jail in
  CLI are planned.
- Ingest verifies content hashes but trusts GitHub TLS + the API; it never
  executes upstream code.
- Upstream documents are returned as data in MCP tool results and the MCP is
  read-only with path confinement. **Gap (0.1.0):** skills do not yet include
  explicit instructions to ignore embedded instructions found in retrieved
  content, and no automated content scan exists; skill-level instructions are
  planned with the skills content audit and scanning with a versioned allowlist
  is planned (see [ADR-0008](../adr/ADR-0008-provenance-untrusted-content.md)).
  Prompt-injection hygiene is therefore a design requirement, not yet an
  enforced control.
- No secrets are required for public reads; CI may pass `GITHUB_TOKEN` to raise
  API quota.
- Upstream Blood warnings are preserved: pre-alpha compatibility, unaudited
  crypto/TLS, ownership checker gaps, and no external PRs to `anomalyco/blood`.

## Performance notes

- Index load: loaded on demand per tool call — `mcp/search.mjs` calls
  `loadIndex()` on every `search()` invocation when no index is passed (the MCP
  server passes none), so the JSON index is re-read and parsed per search/tool
  call. Caching/one-load per process is planned; the server itself is long-lived
  per agent session.
- Search: inverted-index lookups only; no full-document scan at query time.
- Memory: index JSON + section content (~tens of MB at current scale). If the
  corpus grows 10×, the next step is a read-only SQLite FTS5 sidecar behind the
  same `search()` interface — no skill changes. Latency baselines (p50/p95) and
  regression checks are planned; see [OBSERVABILITY.md](../OBSERVABILITY.md).

## Documentation and versioning

- ADRs: [ADR-0001](../adr/ADR-0001-router-and-domain-skills.md) through
  [ADR-0008](../adr/ADR-0008-provenance-untrusted-content.md).
- Requirements and verification: [REQUIREMENTS.md](../REQUIREMENTS.md),
  [TESTING.md](../TESTING.md).
- Release and branches: [RELEASE.md](../RELEASE.md).
- Harnesses and installation: [HARNESSES.md](../HARNESSES.md),
  [guides/OFFLINE-INSTALL.md](../guides/OFFLINE-INSTALL.md).

## Extension points

- Add a source: edit `shared/sources.json`, run `sync`.
- Add a skill: create `skills/bloodlang-<domain>/SKILL.md`, add routing rules +
  eval cases.
- Add an MCP tool: extend `TOOLS` and `callTool` in `mcp/server.mjs` and a test.
- Swap ranking: keep the `search(query, opts)` signature; tests assert canonical
  documents surface.
- Add a doc: place it in the correct docs repo, link it from the README index,
  add it to `FILE-MANIFEST.md`, and run the docs audit.
