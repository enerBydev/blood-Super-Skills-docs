# ADR-0009 — Observability of five pillars with deterministic artifacts and redaction

## Status

accepted — 2027-01-01

## Context

The skill needs evidence of health, performance, execution lineage, reproducible
reporting and regression protection without adding dependencies, network calls,
non-determinism or leaking user queries/content/secrets into logs. Earlier
documentation described five observability pillars as planned contracts; the
implementation had to prove them with real commands, artifacts and tests.

## Decision

Implement a zero-dependency observability layer shared by CLI, MCP and pipeline:

- **Core (`tools/lib/observability.mjs`):** run/span context with AsyncLocalStorage,
  append-only JSONL traces, per-run metric files, injectable clock/id for tests,
  and deep redaction/sanitization (key allowlist, enum validation, non-reversible
  markers, secret/path scrubbing). Default directory is
  `os.tmpdir()/bloodlang-observability`, overridable with
  `BLOODLANG_OBSERVABILITY_DIR`; observability never writes inside the installed
  package by default and never breaks CLI/MCP behavior on failure.
- **Monitorear (`monitor`):** seven deterministic checks (manifest, lock, skills,
  routing, guides, index freshness, freshness age with warn vs fail semantics).
- **Medir (`bench`):** p50/p95 for `search`, `route`, `index_load`, `mcp_message`
  with batched microbenchmarks, per-benchmark 8× factors, noise floors and up to
  3 `--check` attempts taking the best p95; versioned baseline without timestamps.
- **Trazar (`trace`):** list/read traces, validate span records, report malformed
  lines; CLI commands emit `command.start`/`command.end` spans; MCP `tools/call`
  emits `tool.<name>` spans with redacted arguments without touching stdout.
- **Observar (`report`, `pipeline`, `doctor`):** byte-identical `health.json` and
  `health.md` (no timestamps/host), report exit 1 only on fail and 0 on warn;
  ordered fail-fast pipeline with parent/child traced runs; deterministic doctor
  checks.
- **Testear:** observability/pipeline/redaction/report tests plus CI jobs and
  scheduled monitor/benchmark workflows with artifacts.

## Consequences

- Operators and agents can inspect health, latency and traces offline and
  reproducibly; artifacts are verifiable and gitignored.
- Sensitive data is redacted by construction; tests assert no raw queries,
  content, absolute paths or secrets appear in traces.
- Bench budgets are deliberately generous (8×/floors) to tolerate shared-runner
  contention while still catching large regressions; small regressions are
  covered by code review and tests rather than noisy microbenchmark gates.
- Adding pipeline steps requires registering them with `registerStep` and tests;
  trace files accumulate outside the repository and are not release artifacts.
