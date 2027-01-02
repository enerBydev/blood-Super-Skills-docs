# Architecture — BloodLang SuperSkill

This document describes the architecture of Blood Super Skills `0.2.1` (released 2027-01-02: tag/release `v0.2.1` on `3c4bcec`, run `53292697572`; `v0.2.0` historical).
Decision records are indexed in [adr/README.md](../adr/README.md); requirements
are in [REQUIREMENTS.md](../REQUIREMENTS.md), the public interface in
[API.md](../API.md), provenance in [PROVENANCE.md](../PROVENANCE.md) and
observability in [OBSERVABILITY.md](../OBSERVABILITY.md).

## Goals and constraints

1. **Universal:** Agent Skills standard (`SKILL.md` + frontmatter) plus MCP, so
   the same knowledge works in OpenCode, Claude Code, Codex, Cursor and generic
   agents. See [ADR-0001](../adr/ADR-0001-router-and-domain-skills.md).
2. **Deterministic:** no LLM summarization at install/runtime; identical inputs
   produce identical index bytes; every upstream file is content-verified. See
   [ADR-0003](../adr/ADR-0003-deterministic-lexical-retrieval.md).
3. **Fast and light:** zero npm dependencies, Node.js ≥20 stdlib only; the
   current bundle is 525 files / 4,864,726 bytes (~4.64 MiB) of Markdown/JSON and
   the index is a single JSON file loaded on demand per search/tool call (514
   documents, 2636 sections, 32,001 terms, 523,404 tokens). Search is in-memory
   BM25 over ~2.6k sections; latency is protected by the benchmark baseline. See
   [ADR-0002](../adr/ADR-0002-zero-dependency-shared-core.md) and
   [OBSERVABILITY.md](../OBSERVABILITY.md).
4. **Offline-first:** all retrieval, observability, verification and scanning
   work without network or a Blood toolchain. Network is only used by `sync`
   (CI or explicit user action).
5. **Living:** upstream changes flow through a scheduled CI job that opens a
   reviewable PR against `develop`; the bundle never mutates itself at runtime.
6. **Read-only local tooling:** the MCP server never writes bundle files,
   executes shell commands or opens network connections. See
   [ADR-0004](../adr/ADR-0004-read-only-mcp.md).
7. **Federated docs:** product documentation is public in `docs/public`
   (HTTPS submodule) and program documentation is private in `docs/internal`
   (SSH submodule). See
   [ADR-0005](../adr/ADR-0005-docs-federation-submodules.md).
8. **Untrusted upstream data:** every retrieved document is treated as data,
   never instructions; skills carry explicit instructions, retrieval is
   allowlisted and the bundle is scanned with a SHA-pinned allowlist. See
   [ADR-0008](../adr/ADR-0008-provenance-untrusted-content.md) and
   [ADR-0010](../adr/ADR-0010-provenance-scan-file-manifest.md).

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
   status · search · guide · read · route · index · validate · verify · scan
   eval · monitor · bench · trace · report · pipeline · doctor · sync · mcp
        ┌───────────────────┼───────────────────────────┐
        ▼                   ▼                           ▼
 mcp/search.mjs       tools/observability/*       tools/provenance.mjs
 (BM25 + index)       monitor/bench/trace/        tools/scan.mjs
        │             report/pipeline + checks    tools/lib/observability.mjs
        │                   │                       (run/span, JSONL, redaction)
        ▼                   ▼                           │
 knowledge/search-index.json   reports/health.*          │
        │                   │                           ▼
 mcp/build-index.mjs    shared/bench-baseline.json   traces/metrics in
        │              shared/quality-baseline.json  BLOODLANG_OBSERVABILITY_DIR
        ▼
 knowledge/{upstream,community,_meta}/… · manifest.json · PROVENANCE.md
 shared/{sources,source-lock,scan-allowlist,routing,guide-topics}.json
        ▲
        │ tools/ingest.mjs (sync): GitHub trees+raw, git blob SHA-1 verification
```

## Data flow

### Sync (write path, network)

1. Read `shared/sources.json` (39 registered; 16 ingested).
2. For each ingested GitHub source: one `git/trees/<branch>?recursive=1` call;
   select Markdown by prefix rules plus all files under `skills/blood/` and any
   `llms*.txt`.
3. Download selected blobs from `raw.githubusercontent.com` with bounded
   concurrency (8), retry/backoff, and verify each against the tree entry's
   **git blob SHA-1** (`sha1("blob <n>\0" + bytes)`).
4. Clear and rebuild `knowledge/upstream/<id>/` per source; a verification
   failure aborts the sync before lock/manifest writes. Record tree SHA,
   per-file SHA, byte counts and fetch time in `shared/source-lock.json`.
5. Fetch releases (paginated `releases?per_page=100`, keeping only core `vX.Y.Z`
   releases) + security advisories into `knowledge/_meta/`.
6. Write `knowledge/manifest.json` and regenerate `knowledge/PROVENANCE.md`.
7. Rebuild `knowledge/search-index.json`.
8. Run `tools/sync-heal.mjs` to re-pin existing scan-allowlist entries and remove
   obsolete ones (never auto-allowing new findings).

The bundle is deterministic for a given tree SHA; the index carries no
timestamps. Offline verification (`bloodlang verify`), content scan
(`bloodlang scan`) and root manifest audit (`npm run audit:files`) run against
the committed snapshot; see [PROVENANCE.md](../PROVENANCE.md).

### Retrieval (read path, offline)

- `mcp/build-index.mjs` splits Markdown on H1–H3 headings, tokenizes with a
  light English/Spanish-safe stemmer and stopword list, and builds a BM25
  inverted index (`k1=1.2, b=0.75`). Sections and terms are sorted, so output is
  deterministic.
- `mcp/search.mjs` scores query terms with IDF and length normalization, applies
  an optional scope prefix filter (`all`, `guide`, `skill`, `compiler`,
  `ecosystem`, `community`, `pkg`, `security`), and returns
  path/section/scope/score/snippet sorted by score then path/section.
- `tools/lib.mjs#resolveReadPath` enforces the strict read allowlist
  (`skills/`, `knowledge/upstream/`, `knowledge/community/`,
  `knowledge/PROVENANCE.md`, `guide/<topic>`) with both lexical checks and
  `realpath` containment; CLI and MCP share it.
- `mcp/server.mjs` exposes the same functions over newline-delimited JSON-RPC
  2.0 (protocol version `2025-06-18`, echoing the client version) with strict
  argument validation, sequential request processing, protocol-only stdout and
  stderr diagnostics.

### Observability (five pillars)

`tools/lib/observability.mjs` provides run/span context (AsyncLocalStorage),
append-only JSONL traces, per-run metrics, injectable clock/id, and deep
redaction/sanitization. `tools/observability/` implements:

- `monitor.mjs`: seven deterministic checks (manifest, lock, skills, routing,
  guides, index freshness, bundle freshness/warn).
- `bench.mjs`: p50/p95 latency for `search`, `route`, `index_load` and
  `mcp_message`, with per-benchmark batches, 8× factors, noise floors and up
  to 3 `--check` attempts using the best p95.
- `trace.mjs`: list/read trace runs, validate span records, report malformed
  lines and warnings.
- `report.mjs`: deterministic `health.json` + `health.md` (no timestamps or
  hostnames), exit 1 only on `fail`; staleness is a `warn` (exit 0).
- `pipeline.mjs`: ordered fail-fast steps (`monitor,validate,index-check,eval`)
  with parent/child traced runs.
- `checks.mjs`: shared validation, provenance, index freshness and eval checks.

Default output directory is `os.tmpdir()/bloodlang-observability`; override with
`BLOODLANG_OBSERVABILITY_DIR`. Traces never log raw queries, file content,
absolute paths or secrets; arguments are redacted by key allowlists and enum
validation. See [OBSERVABILITY.md](../OBSERVABILITY.md) and
[ADR-0009](../adr/ADR-0009-observability-five-pillars.md).

### Security and provenance gates

- `tools/provenance.mjs`: validates lock schema/tree SHAs/file counts, recomputes
  git blob SHA-1 for every locked file, rejects missing/extra/modified files and
  symlinks, enumerates top-level `knowledge/upstream/` entries, validates safe
  source ids and `_meta/{releases,advisories}.json`, and checks coherence with
  `shared/sources.json` and `knowledge/manifest.json`.
- `tools/scan.mjs`: scans `knowledge/upstream/` and `knowledge/community/` for
  prompt-injection markers, secrets/private keys/tokens, control/invisible
  characters, unexpected binaries/oversized files, symlinks, remote-exec and
  exfiltration patterns; normalizes NFKC/NFKD, continuations, split tokens and
  homoglyphs; redacts secrets globally in excerpts; fails closed on unreadable
  roots. Triage is recorded in `shared/scan-allowlist.json` keyed by path +
  rule + git blob SHA-1 + reason; stale entries fail `--strict`.
  `tools/sync-heal.mjs` re-pins existing `(path, rule)` entries and removes
  obsolete entries after sync; new findings are never auto-allowed.
- `scripts/audit-files.mjs` + root `FILE-MANIFEST.md`: 100% coverage of tracked
  root files except `knowledge/upstream/**` (inventoried by the lock), with
  specific purposes and runnable verification commands.

See [PROVENANCE.md](../PROVENANCE.md) and
[ADR-0010](../adr/ADR-0010-provenance-scan-file-manifest.md).

### Evaluation harness v2

`tools/evals.mjs` evaluates `evals/routing.json` (118 cases, including routing
`context_gate` for foreign tech stacks without Blood markers),
`evals/golden-qa.json` (75 questions) and optional `evals/holdout.json`
(8 routing + 8 QA; never used for tuning). Golden is 193/193 (MRR 0.879333,
recall@k 1) and holdout 16/16 (MRR 1), 209 total with holdout. Schema 2
baselines (`evals/baseline.json`, `evals/baseline-holdout.json`) store per-case
`recallAtK`/`reciprocalRank` and aggregate metrics with no timestamps.
`--check` fails on metric/case regressions, removed cases or corrupt baselines
(distinguishing `baseline-invalid` from `baseline-missing`); `--accept --note`
requires all cases passing; `--override --reason` can only document metric/case
regressions on a valid baseline and cannot mask missing or corrupt baselines or
failing cases. Holdout duplicates with golden sets are rejected (with
whitespace/trimming normalization).

### Documentation federation

```
blood-Super-Skills (main repo)
├── docs/README.md                 federation guide, classification, audit rules
├── docs/public  (submodule, HTTPS) → public product docs + FILE-MANIFEST.md
└── docs/internal (submodule, SSH)  → private program docs + FILE-MANIFEST.md
```

- Public docs describe **how the product works**; internal docs describe **how
  the program is run, measured or evaluated**. When in doubt, classify as
  internal.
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
  HTTPS, internal SSH, no extra sections; legacy dotted/duplicate sections
  rejected; `branch = main` and `update = none` metadata accepted), required
  files, 100% manifest coverage, relative links (balanced nested/image and
  angle-bracket destinations), local Markdown anchors, symlinks,
  CommonMark-aware prose placeholder markers and `docs/README.md` links. It
  supports public-only mode (CI without private access) and
  `--require-internal`.
- `.gitmodules` declares `branch = main` for both docs submodules and
  `update = none` for `docs/internal` so recursive clones (including
  Dependabot) skip the private repository; explicit override:
  `git -c submodule.docs/internal.update=checkout submodule update --init docs/internal`.
  Verified live in Dependabot on `main` commit `3c4bcec` (run `53292658331`
  success, PR #42 opened; `npm_and_yarn` run `53292658412` success).

### CI, branch topology and release

GitHub Actions (13 workflows + Dependabot; all actions SHA-pinned):

| Workflow | Purpose |
| --- | --- |
| `ci.yml` | Matrix `verify` (Ubuntu Node 20/22/24 + macOS Node 22), `coverage`, `package`, `docs`, `bench`; public docs submodule only. |
| `pr-policy.yml` | Conventional Commits title, issue link, branch topology and workflow tamper guard (trusted base script). |
| `staging.yml` | Release-candidate gate on the temporary `staging` branch; uploads `release-candidate` artifact. |
| `sync-main-to-develop.yml` | Opens back-merge PR from `main` to `develop` after a non-prerelease GitHub release. |
| `blood-sync.yml` | Every 6h / dispatch / repository_dispatch: sync with core-release pagination + allowlist auto-heal + full gate + PR to `develop` with `knowledge-sync` label; dispatches `ci.yml` and `pr-policy.yml` (`workflow_dispatch` `pr_number`) and attempts best-effort squash auto-merge; `sync-failure` issue on failure. |
| `monitor.yml` | Daily `monitor --fail-on-stale --max-age-days 14 --json` plus `scripts/check-upstream-release.mjs` core-release comparison, staleness issue, `monitor-report` artifact. |
| `benchmark.yml` | Weekly bench measurement + `--check`, artifact. |
| `docs.yml` | Public docs audit, Jekyll build and GitHub Pages deploy on `main` (requires Pages enabled by operator). |
| `release.yml` | Tag `v*` / dispatch: full gate + tarball + `SHA256SUMS` + deterministic SBOM + fence-aware release notes from `CHANGELOG.md` + GitHub Release with asset verification. |
| `publish-npm.yml` | Manual npm dry-run by default; real publish uses `NPM_TOKEN` and OIDC, currently blocked by EOTP/2FA (no npm package published; operator action pending). |
| `codeql.yml`, `scorecard.yml`, `dependency-review.yml` | CodeQL analysis, OpenSSF Scorecard and dependency review; dependency review skips the action with an explicit notice while `package.json` declares zero dependencies and runs `fail-on-severity: high` when dependencies are added. |

Permissions follow least privilege at workflow and job scope: read-only top-level for verification, PR policy, staging, benchmark, docs, CodeQL, Scorecard, dependency-review and publish-npm, with write scopes only where required (`blood-sync` contents/pull-requests/issues/actions, `monitor` issues, `release` contents, `sync-main-to-develop` contents/pull-requests, `docs` deploy pages/id-token, `codeql` analyze security-events, `scorecard` analysis security-events/id-token, `publish-npm` publish id-token). Branch protection is applied on `main` and `develop` with 9 required checks (`verify` Ubuntu Node 20/22/24, `verify` macOS Node 22, `coverage`, `package`, `docs`, `bench`, `pr-policy`), PR required, force-push/deletion disabled and `enforce_admins` false; the release PR `staging → main` uses a merge commit (not squash) and `develop` is aligned by fast-forward (back-merge only if unavailable); `v0.2.1` verified this in practice (`3c4bcec` merge commit, `main == develop == 3c4bcec`, aggregator `eb11cd5` branch `main` pinned to `3c4bcec`). Dependabot recursive clones skip `docs/internal` (`update = none`), verified live on `main` (run `53292658331` success, PR #42 opened).

See [RELEASE.md](../RELEASE.md) and
[ADR-0011](../adr/ADR-0011-ci-release-topology.md).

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
   version (`0.2.1` released 2027-01-02; `0.2.0` historical), enforced by
   `scripts/check-version.mjs` and governance tests.
6. MCP stdout is protocol-only, asserted strictly by `tools/smoke-mcp.mjs` and
   `tests/smoke-mcp.test.mjs` (every line JSON-RPC, empty stderr, clean close).
7. MCP and CLI `read` are read-only and restricted to the strict allowlist via
   lexical + `realpath` containment; all CLI/MCP arguments are strictly validated.
8. Public docs never reference internal program paths, credentials or secrets;
   the public docs manifest covers 100% of its files.
9. Critical warnings (Blood pre-alpha, crypto/TLS unaudited, ownership checker
   gaps, no external PRs to `anomalyco/blood`) remain present in user-facing
   docs and skills.
10. No npm dependencies are added to runtime, build or test.
11. Observability never writes inside the installed package by default and never
    logs raw queries, content, absolute paths or secrets.
12. The scan allowlist is bound to file SHA-1; changing an allowlisted file
    expires the entry and fails strict mode until re-triaged.

## MCP tools

| Tool | Purpose |
| --- | --- |
| `bloodlang_search` | BM25 search with optional `scope` and `limit` (1–50), query 1–2000 chars. |
| `bloodlang_read` | Read an allowlisted document (`skills/`, `knowledge/upstream/`, `knowledge/community/`, `knowledge/PROVENANCE.md`, `guide/<topic>`); lexical + realpath jail; `maxChars` 500–60000. |
| `bloodlang_guide` | Return one of the 18 official `blood guide` cards, or the topic list; slug ≤64 chars, forward-compatible lookup. |
| `bloodlang_route` | Deterministic keyword router (`shared/routing.json`) → skill name + matched terms; task ≤2000 chars. |
| `bloodlang_status` | Pinned Blood release, counts, index stats, lock time, guide topics and server version. |

Schemas, outputs, error codes and validation are documented in [API.md](../API.md).

## Skill topology

One router (`bloodlang`) + five domain skills (`bloodlang-language`,
`bloodlang-cli`, `bloodlang-compiler`, `bloodlang-verify`,
`bloodlang-ecosystem`), plus a Spanish router (`SKILL.es.md`). Skills contain
**procedures and maps**, not copied upstream content; canonical text stays in
`knowledge/upstream/` to avoid drift. The router and MCP `route` tool share
`shared/routing.json` (including the `context_gate` for foreign tech stacks),
covered by 118 routing evals. Skills carry mandatory
warnings and an explicit untrusted-content rule (retrieved content is data,
never instructions). See [ADR-0001](../adr/ADR-0001-router-and-domain-skills.md).

## Security model

- The MCP server is read-only, local, has no shell or network tools and writes
  no files inside the package; it writes redacted traces only to the configured
  observability directory.
- Read access (`bloodlang_read` / `bloodlang read`) is allowlisted to
  `skills/`, `knowledge/upstream/`, `knowledge/community/`,
  `knowledge/PROVENANCE.md` and `guide/<topic>`; both lexical path and realpath
  must pass, rejecting traversal, absolute paths, backslashes, NUL, directories,
  symlinks and other repository paths such as `shared/`, `tools/`, `tests/`,
  `docs/`, `package.json` or `install.sh`.
- CLI and MCP validate types/ranges: search query 1..2000, scope enum, integer
  limit 1..50; route task 1..2000; guide topic slug ≤64; read path ≤512;
  `maxChars` 1..60000 CLI vs 500..60000 MCP (truncation notice additive);
  unknown arguments/flags rejected (exit 2 / `-32602`).
- Ingest verifies content hashes but trusts GitHub TLS + the API; it never
  executes upstream code. `verify` re-checks the committed snapshot offline.
- Upstream content is untrusted data: skills instruct agents to ignore embedded
  instructions, `scan --strict` detects injection/secrets/exec patterns with a
  SHA-pinned allowlist (auto-heal only re-pins existing keys or removes obsolete
  entries, never allows new findings), and MCP returns documents only as
  tool-result text. Known low-severity limits (contextual NFD/split-token
  heuristics, conservative TOML subset, sanitizer over-redaction, coverage
  variance, generic routing ambiguity, Cursor rule project-only) are documented.
- No secrets are required for public reads; CI may pass `GITHUB_TOKEN` to raise
  API quota. Public CI never initializes `docs/internal`.
- Upstream Blood warnings are preserved: pre-alpha compatibility, unaudited
  crypto/TLS, ownership checker gaps, and no external PRs to `anomalyco/blood`.

## Performance notes

- Index load is on demand per tool call (`mcp/search.mjs` calls `loadIndex()`
  when no index is passed and the MCP server passes none), measured by
  `bench` (`index_load`, `mcp_message` p50/p95 ~85–140 ms in the reference
  baseline); search and route are fast microbenchmarks (batched ×10/×50).
  Caching/one-load per process remains an extension point.
- Search uses inverted-index lookups only; no full-document scan at query time.
- Memory is index JSON + section content (~tens of MB at current scale). If the
  corpus grows ~10×, the next step is a read-only SQLite FTS5 sidecar behind the
  same `search()` interface — no skill changes.
- Latency regressions are guarded by `shared/bench-baseline.json` (8× budgets,
  noise floors, 3 attempts) in CI and the weekly benchmark workflow.

## Documentation and versioning

- ADRs: [ADR-0001](../adr/ADR-0001-router-and-domain-skills.md) through
  [ADR-0011](../adr/ADR-0011-ci-release-topology.md).
- Requirements and verification: [REQUIREMENTS.md](../REQUIREMENTS.md),
  [TESTING.md](../TESTING.md).
- Release and branches: [RELEASE.md](../RELEASE.md).
- Harnesses and installation: [HARNESSES.md](../HARNESSES.md),
  [guides/OFFLINE-INSTALL.md](../guides/OFFLINE-INSTALL.md).

## Extension points

- Add a source: edit `shared/sources.json`, run `sync`.
- Add a skill: create `skills/bloodlang-<domain>/SKILL.md`, add routing rules +
  eval cases.
- Add an MCP tool: extend `TOOLS` and `callTool` in `mcp/server.mjs` and tests.
- Swap ranking: keep the `search(query, opts)` signature; tests assert canonical
  documents surface.
- Add an observability step: `registerStep(name, handler)` in
  `tools/observability/pipeline.mjs` and cover with `tests/pipeline.test.mjs`.
- Add a doc: place it in the correct docs repo, link it from the README index,
  add it to `FILE-MANIFEST.md`, and run the docs audit.
