# Observability

Observability for Blood Super Skills applies the five pillars — **Monitorear,
Medir, Trazar, Observar, Testear** — to the skill's operation, not only to code.
All five pillars are implemented and verifiable in `0.2.1` with zero
dependencies (Node.js ≥20 stdlib) and deterministic artifacts.

## Status summary (0.2.1)

| Pillar | Commands / artifacts | Verified state (0.2.1) |
| --- | --- | --- |
| **Monitorear** | `bloodlang monitor [--json] [--fail-on-stale] [--max-age-days N]`; daily `monitor.yml` with `scripts/check-upstream-release.mjs`; staleness issue; artifact | 7 deterministic checks (manifest, lock, skills, routing, guides, index, freshness); healthy 7/7 ok, warnings vs failures distinct; CI daily `--fail-on-stale --max-age-days 14` plus upstream Blood core release check. |
| **Medir** | `bloodlang bench [--json] [--runs N] [--warmup N] [--write-baseline] [--check]`; `shared/bench-baseline.json`; weekly `benchmark.yml`; `bloodlang eval --json/--check` baselines; `npm run test:coverage` gate | p50/p95 for search/route/index_load/mcp_message; per-benchmark batches/floors/8× factors and up to 3 check attempts; eval 118 routing + 75 QA (MRR 0.879333) + 16 holdout (MRR 1), 209 total; coverage thresholds 90/80/92 met (stored measured 7492/7993 lines = 93.73%, 2744/3234 branches = 84.85%, 540/563 functions = 95.91% over 22 instrumented files; reruns ~93.75/85.02/95.93). |
| **Trazar** | Run/span context in `tools/lib/observability.mjs`; append-only JSONL traces; `bloodlang trace [runId\|--last] [--list] [--json]`; CLI and MCP spans with redaction | CLI `command.start`/`command.end` spans; MCP `tool.<name>` spans with allowlisted/redacted arguments; pipeline parent/child runs; `BLOODLANG_OBSERVABILITY_DIR` (default `os.tmpdir()/bloodlang-observability`). |
| **Observar** | `bloodlang report [--json] [--out <dir>]` (deterministic `health.json` + `health.md`); `bloodlang pipeline [--steps a,b,c] [--json]`; `bloodlang doctor [--json]` | Byte-identical reports (no timestamps/hostnames); pipeline default `monitor,validate,index-check,eval` fail-fast with traced child runs; doctor deterministic core checks. |
| **Testear** | `node --test tests/*.test.mjs`; coverage gate; golden/holdout eval baselines; docs audit; verify/scan/audit:files; CI matrix and policy tests | 402 tests (both docs submodules; 389+13 skips without; 395+7 public-only); Node 20/22/24 + macOS 22; 3 coverage-gate tests skip on Node <22; bench/coverage/package/docs jobs in CI. |

## Shared observability core and directory

- `tools/lib/observability.mjs` provides run/span context (AsyncLocalStorage),
  append-only JSONL traces, per-run metrics, an injectable clock/id for tests,
  and redaction/sanitization helpers.
- Output directory: `BLOODLANG_OBSERVABILITY_DIR`; when unset defaults to
  `os.tmpdir()/bloodlang-observability`. Observability **never writes inside the
  installed package** unless the env var points there; failures never affect
  CLI output or MCP responses.
- Artifacts:
  - `$BLOODLANG_OBSERVABILITY_DIR/traces/<runId>.jsonl` — append-only span records
    (`schema: 1`, `type: "span"`, `runId`, `spanId`, `parentId`, `name`, timestamps,
    duration, status, sanitized attrs, counters, optional sanitized error).
  - `$BLOODLANG_OBSERVABILITY_DIR/metrics/<runId>.json` — per-run aggregate
    (status, duration, span stats, sorted counters).
  - `reports/health.json` and `reports/health.md` — deterministic health report
    (default directory `reports/` under the inspected root; gitignored).
  - `shared/bench-baseline.json`, `shared/quality-baseline.json`,
    `evals/baseline.json`, `evals/baseline-holdout.json` — versioned baselines
    with no volatile timestamps.
  - `shared/scan-allowlist.json` — SHA-pinned triage allowlist auto-healed by
    `tools/sync-heal.mjs` after sync (re-pin existing entries, remove obsolete
    entries, never add new findings).
- Privacy and redaction:
  - MCP tool arguments are deep-redacted: only schema-allowed keys are included,
    `scope` may be preserved only when it is an exact enum member, and all other
    strings become non-reversible `[redacted len=… sha256=…]` markers; unknown
    keys are omitted and counted in `__redactedKeys`.
  - CLI argv keeps flag names and redacts values (`--flag=[redacted]` or marker).
  - Sensitive keys (`query`, `task`, `content`, `path`, `secret`, `token`,
    `password`, `authorization`, `cookie`, `prompt`, `input`, `output`, etc.)
    are never stored raw. Free-form text/errors are scrubbed of secrets,
    bearer/basic headers, tokens and absolute/path-like strings and capped in
    length. Sanitizer hardening in 0.2.1 may over-redact borderline punctuation
    (accepted low residual; no known secret leak).
  - No document content, raw queries, absolute paths, hostnames or secrets are
    written to traces; MCP stdout stays protocol-only.

## 1. Monitorear

**Purpose:** detect unhealthy or stale state before an agent relies on the
bundle.

```bash
bloodlang monitor [--json] [--fail-on-stale] [--max-age-days N]
# npm script: npm run observe:monitor  (monitor --json)
```

Seven deterministic checks: `manifest` (bundle name, `bloodLatest` pin, counts,
sources, tree SHAs, file counts), `lock` (sources present, tree SHA/fileCount
coherence with manifest), `skills` (≥5 valid `SKILL.md` frontmatter names and
descriptions), `routing` (default skill and rule targets exist, non-empty
keywords), `guides` (18 registered topics and guide cards exist), `index`
(committed index matches fresh rebuild), `freshness` (age from
`manifest.generatedAt`/`lock.generatedAt` vs `--max-age-days`, default 30;
stale is `warn`, not `fail`).

- Output: JSON `{ schema, ok, healthy, status, maxAgeDays, failOnStale, summary:
  { ok, warn, fail, total }, checks: [{ id, ok, status, detail }] }`, or human
  lines `[status] id: detail`.
- Exit codes: `0` healthy, or warning state without `--fail-on-stale`; `1` any
  `fail` check, or `warn` when `--fail-on-stale` is set; `2` usage errors.
- Verified output (`node tools/cli.mjs monitor --json`, 2027-01-02 snapshot):

```json
{
  "schema": 1,
  "ok": true,
  "healthy": true,
  "status": "ok",
  "maxAgeDays": 30,
  "failOnStale": false,
  "summary": { "ok": 7, "warn": 0, "fail": 0, "total": 7 },
  "checks": [
    { "id": "manifest", "ok": true, "status": "ok", "detail": "bundle=blood-super-skills bloodLatest=v0.0.30 sources=16" },
    { "id": "lock", "ok": true, "status": "ok", "detail": "sources=16 locked=16" },
    { "id": "skills", "ok": true, "status": "ok", "detail": "6 skills" },
    { "id": "routing", "ok": true, "status": "ok", "detail": "default=bloodlang rules=5" },
    { "id": "guides", "ok": true, "status": "ok", "detail": "18 topics" },
    { "id": "index", "ok": true, "status": "ok", "detail": "sections=2636 fresh=true" },
    { "id": "freshness", "ok": true, "status": "ok", "detail": "generatedAt=2027-01-02T02:55:08.864Z maxAgeDays=30" }
  ]
}
```

- CI: `monitor.yml` runs daily 07:00 UTC and on dispatch with
  `monitor --fail-on-stale --max-age-days 14 --json`, then queries
  `repos/anomalyco/blood/releases?per_page=100` (paginated) and runs
  `scripts/check-upstream-release.mjs --releases reports/upstream-releases.json
  --manifest knowledge/manifest.json --json` to compare the newest core
  `vX.Y.Z` release with `manifest.bloodLatest` (satellite tags ignored).
  Freshness/staleness or an upstream-behind result opens/updates a `staleness`
  issue with both details, uploads the `monitor-report` artifact
  (`monitor.json` + `upstream-release.json`) and fails the run. `ci.yml` runs
  monitor advisory-only and uploads observability reports.
- `scripts/check-upstream-release.mjs` can also be run locally against a saved
  releases payload:
  `node scripts/check-upstream-release.mjs --releases <file> --manifest knowledge/manifest.json [--json] [--fail-on-stale]`
  (exit 0 ok/not behind, 1 behind with `--fail-on-stale` or invalid input, 2 usage).

## 2. Medir

**Purpose:** measure quality and performance quantitatively, with versioned
baselines and no invented thresholds.

### Benchmarks

```bash
bloodlang bench [--json] [--runs N] [--warmup N] [--write-baseline] [--check] [--baseline <path>]
# defaults: --runs 5 --warmup 2; --check compares against shared/bench-baseline.json
```

Measures p50/p95/min/max/mean for four benchmarks: `search` (BM25 query over
guides), `route` (deterministic router), `index_load` (load/parse search
index), `mcp_message` (in-process `tools/call bloodlang_status`). Policy in
`shared/bench-baseline.json`:

| Benchmark | Batch | p50 factor / floor | p95 factor / floor | Notes |
| --- | --- | --- | --- | --- |
| `search` | 10 | 8× / 15 ms | 8× / 30 ms | batched to average scheduler preemption |
| `route` | 50 | 8× / 2 ms | 8× / 5 ms | fast microbenchmark floor |
| `index_load` | 1 | 8× / 0 ms | 8× / 0 ms | reference ~92 ms p50 |
| `mcp_message` | 1 | 8× / 0 ms | 8× / 0 ms | reference ~87 ms p50 |

`--check` compares measured p50/p95 against the per-benchmark budgets and
retries up to **3 attempts**, merging the best p95 (then p50) per benchmark;
this is contention-tolerant on shared CI runners while catching large
regressions (>8× for index/message, 50×-class route and 20×-class search above
their floors). `--write-baseline` writes the baseline without timestamps or host
data. Exit codes: `0` ok, `1` baseline missing/invalid or regression, `2` usage.

Verified check output (`node tools/cli.mjs bench --json --check`, 2027-01-02,
machine-dependent latency values):

```json
{
  "schema": 1,
  "ok": true,
  "workload": { "runs": 5, "warmup": 2 },
  "benchmarks": {
    "search": { "samples": 5, "p50Ms": 3.55, "p95Ms": 4.407 },
    "route": { "samples": 5, "p50Ms": 0.682, "p95Ms": 0.729 },
    "index_load": { "samples": 5, "p50Ms": 330.298, "p95Ms": 576.113 },
    "mcp_message": { "samples": 5, "p50Ms": 188.448, "p95Ms": 198.177 }
  },
  "baseline": { "file": "shared/bench-baseline.json", "ok": true, "failures": [], "attempts": 1 }
}
```

- CI: `benchmark.yml` runs weekly (Monday 05:15 UTC) and on dispatch on Node 24,
  uploading `benchmark-reports` (`reports/bench.json`,
  `reports/bench-check.json`); `ci.yml` `bench` job runs measure + `--check` and
  uploads `bench`.

### Eval and coverage metrics

- `bloodlang eval --json` reports per-set totals, pass rate, recall@k/MRR for QA,
  per-case `recallAtK`/`reciprocalRank`, holdout results and `--check` status.
  Current: golden 118 routing + 75 QA = 193/193 (MRR 0.879333, recall@k 1),
  holdout 8+8 = 16/16 (MRR 1), 209 total with holdout; schema 2 baselines in
  `evals/`. Semantic QA expectations can drift with upstream prose changes and
  may require curation.
- `npm run test:coverage` enforces thresholds `shared/quality-baseline.json`
  (90 lines / 80 branches / 92 functions) against the stored measured baseline
  (7492/7993 lines = 93.73%, 2744/3234 branches = 84.85%, 540/563 functions =
  95.91%; reruns around 93.75/85.02/95.93%) over 22 instrumented files (Node ≥22;
  CI Node 24). See [TESTING.md](TESTING.md).

## 3. Trazar

**Purpose:** explain what happened in a CLI command or MCP call without leaking
sensitive content.

- CLI: every command creates a run `cli.<command>` (service `bloodlang-cli`) with
  a `command.start` span (attrs `command`, redacted `args`) emitted before
  execution and a `command.end` span (status, duration, `exitCode` counter) on
  exit. This is best-effort and never affects output or exit codes.
- MCP: each `tools/call` creates a run/span `tool.<name>` (service
  `bloodlang-mcp`) with redacted arguments, `resultChars` counter and sanitized
  error on failure; stdout remains protocol-only.
- Pipeline: parent run `pipeline` plus child runs `step.<name>` linked by
  `parentRunId`, with parent/child spans.

```bash
bloodlang trace --list [--json]
bloodlang trace --last [--json]
bloodlang trace <runId> [--json]
```

`trace --list` returns run summaries sorted by start time with status, span
count, duration, malformed-line count and warnings. `trace <runId>` returns
spans sorted parent-first, metrics (if present) and warnings. Malformed JSONL
lines are skipped and reported as warnings; symlinked or empty entries are
ignored. Exit codes: `0` ok; `1` trace not found/no traces/read error; `2` usage.

Verified CLI trace sample (`bloodlang trace <runId> --json` for `cli.eval`):

```json
{
  "runId": "628b4efd-7f66-4a8f-922d-68db599ffda5",
  "name": "cli.eval",
  "service": "bloodlang-cli",
  "status": "ok",
  "spanCount": 2,
  "durationMs": 1220,
  "malformedLines": 0,
  "warnings": [],
  "spans": [
    { "name": "command.start", "status": "ok", "durationMs": 0,
      "attrs": { "command": "eval", "args": ["--check", "--holdout"] } },
    { "name": "command.end", "status": "ok", "durationMs": 1220,
      "attrs": { "command": "eval" }, "counters": { "exitCode": 0 } }
  ]
}
```

## 4. Observar

**Purpose:** produce a reproducible health picture and run ordered checks with
fail-fast semantics.

### Report

```bash
bloodlang report [--json] [--out <dir>]
# default output: <root>/reports/health.json + health.md
```

Aggregates monitor, eval, provenance counts/index stats and five-pillar coverage
into deterministic `health.json` and `health.md`. There are no timestamps or
hostnames; two runs produce byte-identical files. Status is `fail` when monitor
has failures or eval fails; `warn` when only freshness is stale; otherwise
`ok`. Exit codes: **`0` for `ok` or `warn`, `1` only for `fail`, `2` usage**.
Verified `health.md` excerpt (2027-01-02):

```markdown
# Blood SuperSkill Health Report

- **Status:** ok
- **Bundle:** blood-super-skills 0.2.1
- **Blood latest:** v0.0.30
- **Bundle generated:** 2027-01-02T02:55:08.864Z

## Eval

- Passed: 193/193
- Routing: 118/118
- Golden QA: 75/75

## Pillar coverage

| Pillar | Covered | Command | Evidence |
| --- | --- | --- | --- |
| monitor | yes | `bloodlang monitor` | 7 checks (7 ok, 0 warn, 0 fail) |
| measure | yes | `bloodlang bench` | p50/p95 benchmarks: search, route, index_load, mcp_message with baseline --check |
| trace | yes | `bloodlang trace` | append-only JSONL spans + per-run metrics in BLOODLANG_OBSERVABILITY_DIR |
| observe | yes | `bloodlang report` | deterministic health.json + health.md aggregation |
| test | yes | `bloodlang eval` | 193/193 eval cases pass; pipeline runs monitor,validate,index-check,eval |

**Coverage:** 5/5 pillars
```

### Pipeline

```bash
bloodlang pipeline [--steps monitor,validate,index-check,eval] [--json]
# available steps: monitor, validate, index-check, eval
```

Runs ordered steps fail-fast; each step is a traced child run with parent/
child lineage. On failure, remaining steps are marked skipped and exit code is
`1`; success `0`; unknown step/usage `2`. Verified output: all four default
steps ok, summary `total=4, ok=4, skipped=0`, status `ok`.

### Doctor

`bloodlang doctor [--json]` reports Node ≥20, bundle/skills validation, index
freshness, provenance summary (525/525 files), docs submodules, HOME harness MCP
config detection for opencode/claude/codex/cursor (including JSONC) and the five
MCP tools. Deterministic (no timestamps, no absolute HOME), exit `0` when core
checks pass (missing harness configs never fail core), `1` core failure.

## 5. Testear

**Purpose:** enforce contracts and prevent regressions.

- `node --test tests/*.test.mjs`: **402 tests** with both docs submodules;
  389 pass + 13 explicit skips without docs submodules; 395 pass + 7 skips
  public-only. CI runs Ubuntu Node 20/22/24 and macOS Node 22.
- Coverage gate: thresholds 90/80/92 met (stored measured 93.73/84.85/95.91;
  reruns ~93.75/85.02/95.93) over 22 instrumented files (Node ≥22; CI Node 24;
  3 gate tests skip on Node <22).
- Evals: golden 193/193 (118 routing + 75 QA, MRR 0.879333) + holdout 16/16
  (MRR 1), `--check` regression gate, 209 total with holdout.
- Provenance/scan/manifest: `verify` 525/525; `scan --strict` 526 files / 7
  allowlisted / 0 unresolved / 0 stale; `audit:files` 126 rows / 126 files.
- Docs audit: `docs:audit` (both) / `docs:audit:public` (CI) /
  `docs:audit:internal` (require both); validates anchors, nested/angle links,
  CommonMark-aware placeholders and `docs/README.md` links.
- MCP smoke: `node tools/smoke-mcp.mjs` asserts full handshake, stdout purity,
  empty stderr and clean close.
- Package smoke: `npm run package:smoke` packs, extracts, runs CLI/MCP and
  checks exclusions.
- Policy/workflow tests: `tests/pr-policy.test.mjs`, `tests/repo-policy.test.mjs`,
  `tests/automation-policy.test.mjs`, `tests/autonomy-sync.test.mjs`, with
  bootstrap simulations in a real git repo and static/parsed YAML checks over
  every workflow.

## Artifacts

| Artifact | Location | Producer |
| --- | --- | --- |
| Trace JSONL | `$BLOODLANG_OBSERVABILITY_DIR/traces/<runId>.jsonl` (default outside package) | CLI/MCP/pipeline |
| Per-run metrics | `$BLOODLANG_OBSERVABILITY_DIR/metrics/<runId>.json` | CLI/MCP/pipeline |
| Health report | `reports/health.json`, `reports/health.md` | `bloodlang report` |
| Benchmark baseline | `shared/bench-baseline.json` | `bloodlang bench --write-baseline` |
| Eval baselines | `evals/baseline.json`, `evals/baseline-holdout.json` | `bloodlang eval --accept --note` |
| Coverage baseline | `shared/quality-baseline.json` | measured baseline + thresholds |
| Sync allowlist heal report | JSON stdout from `tools/sync-heal.mjs --json` | `bloodlang sync` / `tools/sync-heal.mjs` |
| Upstream release check | `reports/upstream-release.json` | `scripts/check-upstream-release.mjs` |
| CI artifacts | `observability-*`, `coverage-log`, `package-tarball`, `bench`, `benchmark-reports`, `monitor-report`, `release-candidate` | GitHub Actions workflows |

## Reproducing the examples

```bash
export BLOODLANG_OBSERVABILITY_DIR=/tmp/bloodlang-observability
node tools/cli.mjs monitor --json
node tools/cli.mjs bench --json --check
node tools/cli.mjs pipeline --json
node tools/cli.mjs report --json --out /tmp/bloodlang-report
node tools/cli.mjs trace --list --json
node tools/cli.mjs trace --last --json
node tools/cli.mjs doctor --json
node tools/sync-heal.mjs --dry-run --json
```

## Honesty rules

- Every command and artifact above is implemented and covered by tests; no
  planned command is presented as available.
- Sample outputs are real verified runs (values may vary slightly with machine
  load for benchmarks, and with snapshot contents for counts).
- Thresholds derive from measured baselines; lowering them requires an explicit
  recorded decision and updated baseline note.

See [TESTING.md](TESTING.md), [PROVENANCE.md](PROVENANCE.md) and
[adr/ADR-0009-observability-five-pillars.md](adr/ADR-0009-observability-five-pillars.md).
