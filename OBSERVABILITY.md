# Observability

Observability for Blood Super Skills applies the five pillars — **Monitorear,
Medir, Trazar, Observar, Testear** — to the skill's operation, not only to code.
This document separates what exists in `0.1.0` from what is planned for
`v0.2.0`; no planned command is presented as already available.

## Status summary (0.1.0)

| Pillar | Planned commands / artifacts | Available today in 0.1.0 |
| --- | --- | --- |
| **Monitorear** | `bloodlang monitor [--json] [--fail-on-stale] [--max-age-days N]`; daily monitor workflow with staleness issue | `bloodlang status`, `bloodlang validate`, `index --check` run manually/CI; no `monitor` command or freshness workflow yet. |
| **Medir** | `bloodlang bench [--json] [--runs N] [--warmup N] [--write-baseline] [--check]`; `shared/bench-baseline.json`; weekly benchmark workflow; eval metrics/baselines | `bloodlang eval` prints pass/fail for 44 cases; no p50/p95 benchmark, no baseline, no metrics JSON yet. |
| **Trazar** | Run/span context (runId, spanId, parentId); append-only trace JSONL; `bloodlang trace`; CLI and MCP spans with redacted args | No tracing yet; MCP stdout is protocol-only by design, but the current smoke test does not assert purity (planned). |
| **Observar** | `bloodlang report [--json] [--out <dir>]` (deterministic `health.json` + `health.md`); `bloodlang pipeline [--steps a,b,c] [--json]`; planned `doctor` | Read-only inspection via `status` JSON, `validate` output and `eval` output; no report/pipeline/doctor yet. |
| **Testear** | `node --test tests/*.test.mjs`; coverage gate; golden/holdout eval baselines; docs audit; CI matrix and workflow policies | 89 tests (64 baseline + 21 governance + 4 install/uninstall e2e); 44/44 evals; validate; index --check; docs audit (local); smoke-MCP (response ids/payloads only). No coverage thresholds, holdout, CI matrix or policy tests yet. |

## 1. Monitorear

**Purpose:** detect unhealthy or stale state before an agent relies on the
bundle.

**Planned (v0.2.0, not available in 0.1.0):**

- Command: `bloodlang monitor [--json] [--fail-on-stale] [--max-age-days N]`.
- Checks: bundle/manifest coherence, source lock, skills, routing, guide
  registration, index freshness and bundle staleness from `generatedAt`.
- Output: structured checks with status; exit 0 when healthy, 1 on failure.
- Scheduled workflow in CI (daily) with `--fail-on-stale --max-age-days 14`
  and idempotent staleness issue creation; uploaded report artifact.
- Contract: must fail on a deliberately broken bundle fixture.

**Current (0.1.0):** manual equivalents are `node tools/cli.mjs status`,
`node tools/cli.mjs validate` and `node tools/cli.mjs index --check`. There is
no aggregation, age policy or scheduled monitor yet. CI does not yet run these
on the full matrix.

## 2. Medir

**Purpose:** measure quality and performance quantitatively, with versioned
baselines and no invented thresholds.

**Planned (v0.2.0):**

- Command: `bloodlang bench [--json] [--runs N] [--warmup N]
  [--write-baseline] [--check]`.
- Measures p50/p95 latency for search, routing, index load and MCP message
  handling.
- Baseline `shared/bench-baseline.json` with no non-reproducible timestamps;
  `--check` compares with a deterministic anti-regression threshold derived
  from measured variance.
- Weekly benchmark workflow uploading artifacts; read-only permissions.
- Eval harness metrics: pass rate, recall@k/MRR when expectation fields are
  defined, JSON output, versioned baselines `evals/baseline.json` and
  `evals/baseline-holdout.json`, `--accept --note` and regression failure.
- Coverage metrics with measured baseline and explicit thresholds.

**Current (0.1.0):**

- Evals execute 44 cases (24 routing + 20 golden QA) and print
  `eval: 44 passed, 0 failed`; no JSON metrics or baselines yet.
- Index size is reported by `status` (480 documents, 2523 sections, 30161
  terms, 491996 tokens in the current snapshot) and `index --check`.
- No benchmark command, no latency baseline, no coverage threshold exist yet;
  thresholds will not be invented before measurement.

## 3. Trazar

**Purpose:** explain what happened in a CLI command or MCP call without leaking
sensitive content.

**Planned (v0.2.0):**

- Library `tools/lib/observability.mjs` (Node stdlib, zero-dep): run/span
  context (`runId`, `spanId`, `parentId`), append-only trace JSONL, per-run
  metrics, injectable deterministic clock for tests, redaction.
- Directory: `BLOODLANG_OBSERVABILITY_DIR`, default
  `os.tmpdir()/bloodlang-observability`; never writes inside the installed
  package unless overridden.
- CLI spans: `command.start` and `command.end` with duration, status and
  counters; MCP spans: `tool.<name>` with duration/status and redacted
  arguments (no document content, no raw search queries, no absolute paths, no
  secrets). MCP stdout stays protocol-only; CLI normal output is unchanged.
- Inspection: `bloodlang trace [runId|--last] [--list] [--json]`.
- Pipeline: parent run correlates steps and child spans.

**Current (0.1.0):** no trace files or spans are emitted. The MCP server is
designed to write only JSON-RPC frames to stdout (`serve()` writes only protocol
responses), but the current `tools/smoke-mcp.mjs` only checks the five response
ids/payloads and ignores stray lines; unit tests call `handleMessage`
in-process. A strict stdout-purity assertion/test is planned for `v0.2.0`.
CLI `status` JSON is deterministic.

## 4. Observar

**Purpose:** produce a reproducible health picture and run ordered checks with
fail-fast semantics.

**Planned (v0.2.0):**

- `bloodlang report [--json] [--out <dir>]`: aggregates monitor, eval,
  provenance summary, counts and pillar coverage into deterministic
  `health.json` and `health.md` (byte-identical across runs, no timestamps or
  hostnames), default directory `reports/`.
- `bloodlang pipeline [--steps a,b,c] [--json]`: ordered steps with fail-fast,
  default `monitor,validate,index-check,eval`, each step traced with a parent
  run.
- `bloodlang doctor [--json]`: Node version, bundle/index, summarized verify
  and harness/MCP config detection without failing when configs are absent.
- Trace inspection via `bloodlang trace` complements health reports.

**Current (0.1.0):** `status`, `validate`, `eval`, `index --check`,
`tests/governance.test.mjs` and `tests/install-uninstall.test.mjs` are the only
observations; there is no report artifact or pipeline runner yet. The repository
`.gitignore` already ignores `reports/`, `coverage/` and `.bloodlang/` (and
`node_modules/`, `.cache/`, `dist/`, `*.log`, `.DS_Store`); this predates the
observability commands, which are not implemented yet.

## 5. Testear

**Purpose:** enforce contracts and prevent regressions.

**Planned (v0.2.0):**

- New suites: contract CLI/MCP, search/router edge cases, determinism, eval
  harness, provenance/scan/file-manifest, read allowlist/install/package/doctor,
  skills content, observability/pipeline, repo/PR/automation policy (see
  [TESTING.md](TESTING.md)).
- Coverage threshold derived from real baseline, test that lowering the
  threshold or breaking a fixture fails.
- Golden/holdout evals with baselines and regression checks.
- CI matrix (Ubuntu Node 20/22/24 + macOS Node 22), docs/public-only audit job,
  package smoke, bench job, security workflows, branch protection evidence.

**Current (0.1.0):**

- `node --test tests/*.test.mjs`: 89 tests passing (64 baseline + 21 governance
  + 4 install/uninstall e2e) on the current tree.
- `node tools/cli.mjs eval`: 44/44.
- `node tools/cli.mjs validate`, `index --check`.
- `node scripts/audit-docs.mjs --require-internal --json`: passes locally.
- `node tools/smoke-mcp.mjs`: MCP stdio smoke passes (checks five response
  ids/payloads; does **not** assert stdout purity).
- `tests/install-uninstall.test.mjs`: install→uninstall e2e in a temporary
  HOME for opencode (managed symlinks removed, user files/foreign symlinks
  preserved, CLI symlink only if managed, idempotent).

## Artifacts: planned vs current

| Artifact | Planned location | Current status |
| --- | --- | --- |
| Trace JSONL | `$BLOODLANG_OBSERVABILITY_DIR/traces/...` (default outside package) | Not produced. |
| Health report | `reports/health.json`, `reports/health.md` | Not produced; `reports/` is already ignored in `.gitignore`. |
| Benchmark baseline | `shared/bench-baseline.json` | Does not exist. |
| Eval baselines | `evals/baseline.json`, `evals/baseline-holdout.json` | Do not exist. |
| Coverage baseline | `shared/quality-baseline.json` | Does not exist. |
| CI artifacts | test/coverage/package/bench reports | CI has no artifact uploads yet. |

## Honesty rules

- Commands and artifacts marked **Planned** are contracts for `v0.2.0`; they
  must not be described as working until implemented and tested.
- No example output is fabricated for planned commands.
- Release `0.2.0` documentation must replace planned labels with real,
  reproducible command outputs as part of final release validation.
