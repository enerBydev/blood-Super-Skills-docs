# Requirements

Functional (FR) and non-functional (NFR) requirements for Blood Super Skills.
Each requirement is verifiable and states its honest status as of version
`0.2.0` (2027-01-01). Status values:

- **Implemented (0.2.0):** present and verifiable today with the listed command.
- **Partial (0.2.0):** the core exists; the listed limitation is explicit.
- **Operator action pending:** implementation exists but remote enablement is performed by the repository operator/orchestrator during release.

## 1. Functional requirements

| ID | Requirement | Verification | Status |
| --- | --- | --- | --- |
| FR-01 | Provide a universal Agent Skills pack: one router skill (`bloodlang`) plus five domain skills (`language`, `cli`, `compiler`, `verify`, `ecosystem`) and a Spanish router. | `node tools/cli.mjs validate`; `node --test tests/skill.test.mjs tests/skills-content.test.mjs`. | Implemented (0.2.0) |
| FR-02 | Route Blood-related tasks deterministically to a skill using shared keyword rules in `shared/routing.json`; CLI and MCP must agree. | `bloodlang route "<task>"`; 109 routing evals in `bloodlang eval`. | Implemented (0.2.0) |
| FR-03 | Provide offline BM25 search over a version-pinned bundle with scopes `all`, `guide`, `skill`, `compiler`, `ecosystem`, `community`, `pkg`, `security` and limit 1–50. | `bloodlang search "<query>" [--scope s] [--limit n]`; MCP `bloodlang_search`; determinism tests. | Implemented (0.2.0) |
| FR-04 | Return official `blood guide` cards by topic, or the topic list. | `bloodlang guide list`; `bloodlang guide ownership`; 17 topics registered in `shared/guide-topics.json`. | Implemented (0.2.0) |
| FR-05 | Read bundled documents by root-relative path while preventing path escape. | `bloodlang read <path>`; MCP `bloodlang_read`; strict allowlist in `tests/read-allowlist.test.mjs`. | Implemented (0.2.0): lexical + realpath allowlist for `skills/`, `knowledge/upstream/`, `knowledge/community/`, `knowledge/PROVENANCE.md` and `guide/<topic>`. |
| FR-06 | Expose CLI commands for status, search, guide, read, route, index, sync, validate, verify, scan, eval, monitor, bench, trace, report, pipeline, doctor, mcp, help. | `node tools/cli.mjs --help`; contract tests. | Implemented (0.2.0) |
| FR-07 | Expose a local MCP stdio server with JSON-RPC 2.0 and tools `bloodlang_search`, `bloodlang_read`, `bloodlang_guide`, `bloodlang_route`, `bloodlang_status`. | `node mcp/server.mjs`; `node tools/smoke-mcp.mjs`; MCP contract tests. | Implemented (0.2.0) |
| FR-08 | Install skills and CLI for OpenCode, Claude Code, Codex, Cursor and generic agents via symlinks without network; uninstall managed links safely. | `./install.sh --harness ...`; `./install.sh --check`; `./install.sh --uninstall`; `tests/install.test.mjs`; `tests/install-uninstall.test.mjs`. | Implemented (0.2.0): portable bash 3.2, five harnesses, backups, idempotency, foreign symlink preservation. |
| FR-09 | Keep the knowledge bundle living: sync from registered sources, verify every ingested blob against its GitHub git blob SHA-1, update lock/manifest/provenance, rebuild the deterministic index, and open reviewable PRs by CI. | `node tools/cli.mjs sync` (network); `blood-sync.yml` opens PRs against `develop`, runs the full gate and maintains a `sync-failure` issue. | Implemented (0.2.0); CI dispatch of the sync-branch workflow is best-effort (documented in RELEASE.md). |
| FR-10 | Federate documentation in two git submodules: public product docs over HTTPS and private program docs over SSH, each with a 100% file manifest, audited for links, placeholders and required files. | `node scripts/audit-docs.mjs --require-internal --json`; `npm run docs:audit:public`; `docs.yml` public-only audit. | Implemented (0.2.0) |
| FR-11 | Provide repository governance: contributing, security, support, code owners, issue/PR templates, editor/git attributes, Keep a Changelog and governance tests. | Root governance files; `tests/governance.test.mjs`. | Implemented (0.2.0) |
| FR-12 | Provide the five observability pillars: monitor, measure, trace, observe, test, with deterministic artifacts and redaction. | `bloodlang monitor`, `bench`, `trace`, `report`, `pipeline`; `tests/observability.test.mjs`, `tests/pipeline.test.mjs`. | Implemented (0.2.0); see [OBSERVABILITY.md](OBSERVABILITY.md). |
| FR-13 | Verify complete offline provenance, scan untrusted content with a versioned allowlist, and audit every tracked root file in a manifest. | `bloodlang verify`; `bloodlang scan --strict`; `npm run audit:files`; root `FILE-MANIFEST.md`. | Implemented (0.2.0): 491/491 files verified; 492 scanned, 6 SHA-pinned allowlisted findings, 0 unresolved/stale; 123 manifest rows. |
| FR-14 | Harden public contracts: strict CLI/MCP argument validation, read allowlist, `doctor`, idempotent installation and MCP registration with backups/dry-run, and verified `npm pack`. | `tests/contract-cli.test.mjs`, `tests/contract-mcp.test.mjs`, `tests/read-allowlist.test.mjs`, `tests/register-mcp.test.mjs`, `tests/doctor.test.mjs`, `npm run package:smoke`. | Implemented (0.2.0) |
| FR-15 | Support golden/holdout evals with reproducible metrics, versioned baselines, `--json`, `--check` and `--accept --note`. | `bloodlang eval --check --holdout`; `tests/eval-harness.test.mjs`, `tests/eval-pipe.test.mjs`. | Implemented (0.2.0): 109 routing + 75 golden QA (MRR 0.876889) + 16 holdout (MRR 1); schema 2 baselines. |
| FR-16 | Provide release engineering: consistent version across files, Keep a Changelog, release candidate gate on temporary `staging`, release with tarball, `SHA256SUMS` and SBOM, npm publish dry-run by default. | `node scripts/check-version.mjs`; `staging.yml`; `release.yml`; `publish-npm.yml`; `tests/automation-policy.test.mjs`. | Implemented (0.2.0); real npm publish requires `NPM_TOKEN` (not configured, not a release blocker). |
| FR-17 | Enforce branch/PR policy: issue branches to `develop`, squash merges, `main` only from `develop`/`staging`/`hotfix/*`, back-merge `main→develop`. | `scripts/check-pr-policy.mjs`; `pr-policy.yml`; `sync-main-to-develop.yml`; `tests/pr-policy.test.mjs`. | Implemented (0.2.0); branch protection/rulesets are applied by the operator with recorded evidence (see [RELEASE.md](RELEASE.md)). |

## 2. Non-functional requirements

| ID | Requirement | Verification | Status |
| --- | --- | --- | --- |
| NFR-01 | Zero npm runtime/build/test dependencies; Node.js ≥20 stdlib only. | `package.json` has no `dependencies`; tests run with `node --test`. | Implemented (0.2.0) |
| NFR-02 | Deterministic outputs: identically rebuilt sections; eval and report artifacts are reproducible; no volatile timestamps in the index. | `node tools/cli.mjs index --check`; determinism tests; two identical `report` runs. | Implemented (0.2.0) |
| NFR-03 | Offline-first runtime: search, read, guide, route and MCP work without network or a Blood toolchain. | Run CLI/MCP with network disabled; bundle and index are committed. | Implemented (0.2.0) |
| NFR-04 | Read-only, local MCP: no shell execution, no network tools, path confinement, protocol-only stdout by design (logs stderr). | `mcp/server.mjs` code review; strict stdout-purity validation in `tools/smoke-mcp.mjs` and `tests/smoke-mcp.test.mjs`; read allowlist tests; trace tests. | Implemented (0.2.0): smoke asserts every stdout line is JSON-RPC, stderr empty and clean close. |
| NFR-05 | Verifiable provenance: every ingested file has declared source, tree SHA and git blob SHA-1 in `shared/source-lock.json`; no hand-edited upstream. | `bloodlang verify` (491/491 files, 16 sources, 4,562,846 bytes), also called by `validate` and summarized by `bloodlang doctor --json`; see [PROVENANCE.md](PROVENANCE.md). | Implemented (0.2.0) |
| NFR-06 | Untrusted upstream content is handled defensively: skills instruct agents to treat retrieved content as data and ignore embedded instructions; MCP is read-only and allowlisted; scanning with SHA-pinned allowlist detects injection/secrets/exec. | `tests/skills-content.test.mjs`; `bloodlang scan --strict`; `tests/scan.test.mjs`; `tests/read-allowlist.test.mjs`. | Implemented (0.2.0): skills carry explicit untrusted-content instructions; 492 files scanned, 6 allowlisted findings, 0 unresolved/stale. |
| NFR-07 | Honest quality gates: no invented thresholds; gates follow `sin-baseline → baseline → gate → ratchet`; coverage/benchmark thresholds derive from measured baselines. | `shared/quality-baseline.json`; `shared/bench-baseline.json`; `tests/coverage-gate.test.mjs`; `tests/observability.test.mjs`. | Implemented (0.2.0): coverage thresholds 90/79/92 from measured baseline; bench budgets 8×/floors with 3 check attempts. |
| NFR-08 | Privacy and redaction in observability: traces/metrics never log raw queries, absolute paths, secrets or document content; observability writes outside the installed package unless overridden. | `tests/observability.test.mjs` redaction/sanitization tests; `BLOODLANG_OBSERVABILITY_DIR` default `os.tmpdir()/bloodlang-observability`. | Implemented (0.2.0) |
| NFR-09 | Documentation integrity: manifests cover 100% of files, relative links resolve, no placeholder markers, no secret-like values in public docs, required warnings preserved. | `npm run docs:audit`; `npm run docs:audit:internal`; `tests/governance.test.mjs`; `npm run audit:files`. | Implemented (0.2.0) |
| NFR-10 | Security hygiene in CI: minimal permissions, no credential-dependent public checks, no private docs submodule in public CI; CodeQL, Scorecard, dependency review and Dependabot configured. | `tests/repo-policy.test.mjs`; `tests/automation-policy.test.mjs`; workflows. | Implemented (0.2.0) |
| NFR-11 | Cross-platform CI coverage: Node 20, 22 and 24 on Ubuntu plus Node 22 on macOS; Windows explicitly out of scope. | `ci.yml` matrix; `tests/repo-policy.test.mjs`. | Implemented (0.2.0) |
| NFR-12 | Packaging integrity: `npm pack` contains skills, shared, knowledge, mcp, tools, adapters, install.sh, public docs, README, AGENTS, LICENSE; excludes private docs, tests, evals, reports, coverage, backups and temp files. | `npm run package:smoke` (real pack/extract/run); `tests/package.test.mjs`. | Implemented (0.2.0): 567 files, ~4.48 MB (4,481,246 bytes), no `docs/internal`, tests, evals, `.git` or author-local paths. |
| NFR-13 | Critical warnings remain visible: Blood pre-alpha, crypto/TLS unaudited, ownership checker gaps, and no external PRs to `anomalyco/blood`. | `tests/governance.test.mjs`; `tests/skills-content.test.mjs`; user-facing docs and skills. | Implemented (0.2.0) |
| NFR-14 | Observed release state is honest: version carriers, changelog, tag, npm and Pages limitations are documented without claiming remote actions that the repository operator has not performed. | `node scripts/check-version.mjs --tag v0.2.0`; `CHANGELOG.md`; [RELEASE.md](RELEASE.md). | Implemented (0.2.0); GitHub Release/Pages/branch protection activation is an operator/orchestrator step after merge. |

## 3. Out of scope

Requirements not covered by `v0.2.0`: reimplementing or fixing the Blood compiler,
auditing Blood crypto/TLS, fixing the Blood ownership checker, upstream PRs to
`anomalyco/blood`, LLM summarization or embeddings in the knowledge pipeline,
npm runtime dependencies, multi-user/network MCP servers, Windows CI, and real
npm publication as a release blocker.
