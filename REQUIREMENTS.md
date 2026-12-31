# Requirements

Functional (FR) and non-functional (NFR) requirements for Blood Super Skills.
Each requirement is verifiable and states its honest status as of version
`0.1.0` (2026-12-31). Status values:

- **Implemented (0.1.0):** present and verifiable today with the listed command.
- **Partial (0.1.0):** a basic form exists; the listed gap is tracked for `v0.2.0`.
- **Planned (v0.2.0):** not implemented in `0.1.0`; contract documented, no false claim.

## 1. Functional requirements

| ID | Requirement | Verification | Status |
| --- | --- | --- | --- |
| FR-01 | Provide a universal Agent Skills pack: one router skill (`bloodlang`) plus five domain skills (`language`, `cli`, `compiler`, `verify`, `ecosystem`) and a Spanish router. | `node tools/cli.mjs validate`; `node --test tests/skill.test.mjs`. | Implemented (0.1.0) |
| FR-02 | Route Blood-related tasks deterministically to a skill using shared keyword rules in `shared/routing.json`; CLI and MCP must agree. | `bloodlang route "<task>"`; 24 routing evals in `bloodlang eval`. | Implemented (0.1.0) |
| FR-03 | Provide offline BM25 search over a version-pinned bundle with scopes `all`, `guide`, `skill`, `compiler`, `ecosystem`, `community`, `pkg`, `security` and limit 1–50. | `bloodlang search "<query>" [--scope s] [--limit n]`; MCP `bloodlang_search`; determinism test. | Implemented (0.1.0) |
| FR-04 | Return official `blood guide` cards by topic, or the topic list. | `bloodlang guide list`; `bloodlang guide ownership`; 17 topics registered in `shared/guide-topics.json`. | Implemented (0.1.0) |
| FR-05 | Read bundled documents by root-relative path while preventing path escape. | `bloodlang read <path>`; MCP `bloodlang_read`; traversal test in `tests/skill.test.mjs`. | Partial (0.1.0): MCP uses realpath jail; strict read allowlist and CLI realpath jail planned. |
| FR-06 | Expose CLI commands for status, search, guide, read, route, index, sync, validate, eval, MCP, help. | `node tools/cli.mjs --help`; command tests. | Implemented (0.1.0) |
| FR-07 | Expose a local MCP stdio server with JSON-RPC 2.0 and tools `bloodlang_search`, `bloodlang_read`, `bloodlang_guide`, `bloodlang_route`, `bloodlang_status`. | `node mcp/server.mjs`; `node tools/smoke-mcp.mjs`; MCP tests. | Implemented (0.1.0) |
| FR-08 | Install skills and CLI for OpenCode, Claude Code, Codex, Cursor and generic agents via symlinks without network. | `./install.sh --harness ...`; `./install.sh --check`; `./install.sh --uninstall`; `node --test tests/install-uninstall.test.mjs` (opencode install→uninstall e2e in a temporary HOME). | Implemented (0.1.0): install/uninstall e2e covered for opencode with temp HOME; full five-harness e2e/CI and hardened register-mcp planned. |
| FR-09 | Keep the knowledge bundle living: sync from registered sources, verify every ingested blob against its GitHub git blob SHA-1, update lock/manifest/provenance, rebuild the deterministic index, and open reviewable PRs by CI. | `node tools/cli.mjs sync` (network); `sync` verifies SHA-1 per file; CI workflow `blood-sync.yml`. | Implemented (0.1.0); failure-issue/staleness monitoring and sync target `develop` planned. |
| FR-10 | Federate documentation in two git submodules: public product docs over HTTPS and private program docs over SSH, each with a 100% file manifest, audited for links, placeholders and required files. | `node scripts/audit-docs.mjs --require-internal --json`; `npm run docs:audit:public`. | Implemented (0.1.0) |
| FR-11 | Provide repository governance: contributing, security, support, code owners, issue/PR templates, editor/git attributes, Keep a Changelog and governance tests. | Root governance files; `tests/governance.test.mjs`. | Implemented (0.1.0) |
| FR-12 | Provide the five observability pillars: monitor, measure, trace, observe, test, with deterministic artifacts and redaction. | Planned commands in [OBSERVABILITY.md](OBSERVABILITY.md): `monitor`, `bench`, `trace`, `report`, `pipeline`. | Planned (v0.2.0) — only `status`, `validate`, `eval`, `index --check` and tests exist in 0.1.0. |
| FR-13 | Verify complete offline provenance, scan untrusted content with a versioned allowlist, and audit every tracked root file in a manifest. | Planned `bloodlang verify`, `bloodlang scan --strict`, `scripts/audit-files.mjs` + root `FILE-MANIFEST.md`. | Partial (0.1.0): per-file lock and sync-time SHA-1 verification exist; standalone verify/scan/manifest planned. |
| FR-14 | Harden public contracts: strict CLI/MCP argument validation, read allowlist, `doctor`, idempotent installation and MCP registration with backups/dry-run, and verified `npm pack`. | Planned contract/install/package tests and `bloodlang doctor --json`. | Planned (v0.2.0) |
| FR-15 | Support golden/holdout evals with reproducible metrics, versioned baselines, `--json`, `--check` and `--accept --note`; current 44 cases remain passing. | `bloodlang eval`; planned `eval --json`/`--check`/`--holdout`. | Partial (0.1.0): 44 cases pass; harness metrics/baselines/holdout planned. |
| FR-16 | Provide release engineering: consistent version across files, Keep a Changelog, release candidate gate on temporary `staging`, release with tarball, `SHA256SUMS` and SBOM, npm publish dry-run by default. | Planned `scripts/check-version.mjs`, `release.yml`, `publish-npm.yml`, `staging.yml`. | Partial (0.1.0): version consistency and Keep a Changelog format enforced by governance tests; workflows planned. |
| FR-17 | Enforce branch/PR policy: issue branches to `develop`, squash merges, `main` only from `develop`/`staging`/`hotfix/*`, back-merge `main→develop`. | Planned `scripts/check-pr-policy.mjs` + workflow policy tests. | Planned (v0.2.0) |

## 2. Non-functional requirements

| ID | Requirement | Verification | Status |
| --- | --- | --- | --- |
| NFR-01 | Zero npm runtime/build/test dependencies; Node.js ≥20 stdlib only. | `package.json` has no `dependencies`; tests run with `node --test`. | Implemented (0.1.0) |
| NFR-02 | Deterministic outputs: index rebuild produces identical sections; eval and report artifacts are reproducible; no volatile timestamps in the index. | `node tools/cli.mjs index --check`; determinism test in `tests/skill.test.mjs`; report identity test planned. | Implemented for index/evals (0.1.0); deterministic report planned. |
| NFR-03 | Offline-first runtime: search, read, guide, route and MCP work without network or a Blood toolchain. | Run CLI/MCP with network disabled; bundle and index are committed. | Implemented (0.1.0) |
| NFR-04 | Read-only, local MCP: no shell execution, no network tools, path confinement, protocol-only stdout by design (logs stderr). | Code review of `mcp/server.mjs` (`serve()` writes only JSON-RPC frames); traversal test; strict stdout-purity assertion/test is planned (the current `tools/smoke-mcp.mjs` only checks the five response ids and ignores stray lines); trace tests planned. | Implemented design (0.1.0); strict purity test, read allowlist and strict validation planned. |
| NFR-05 | Verifiable provenance: every ingested file has declared source, tree SHA and git blob SHA-1 in `shared/source-lock.json`; no hand-edited upstream. | `validate` checks counts; sync verifies SHA-1; full offline `verify` planned. | Partial (0.1.0) |
| NFR-06 | Untrusted upstream content is handled defensively: MCP returns it as tool results and is read-only with path confinement; skill-level instructions to ignore embedded instructions and automated content scanning/allowlist are planned for `v0.2.0`. | Code review of MCP; skill content test and scan rules/allowlist with per-file SHA planned. | Partial (0.1.0): read-only MCP/path confinement only; skills do not yet contain explicit untrusted-content instructions and no automated scan exists. |
| NFR-07 | Honest quality gates: no invented thresholds; gates follow `sin-baseline → baseline → gate → ratchet`; coverage/benchmark thresholds derive from measured baselines. | Governance/policy docs; coverage floor test and eval regression test planned. | Implemented policy (0.1.0); coverage/benchmark gates planned. |
| NFR-08 | Privacy and redaction in observability: traces/metrics never log raw queries, absolute paths, secrets or document content; observability writes outside the installed package unless overridden. | Planned redaction tests and trace inspection. | Planned (v0.2.0) |
| NFR-09 | Documentation integrity: manifests cover 100% of files, relative links resolve, no placeholder markers, no secret-like values in public docs, required warnings preserved. | `npm run docs:audit`, `tests/governance.test.mjs`. | Implemented (0.1.0) |
| NFR-10 | Security hygiene in CI: minimal permissions, no credential-dependent public checks, no private docs submodule in public CI. | Planned workflow policy tests and CI configuration. | Planned (v0.2.0) |
| NFR-11 | Cross-platform CI coverage: Node 20, 22 and 24 on Ubuntu plus Node 22 on macOS; Windows explicitly out of scope. | Planned CI matrix. | Planned (v0.2.0) |
| NFR-12 | Packaging integrity: `npm pack` contains skills, shared, knowledge, mcp, tools, adapters, install.sh, docs, README, AGENTS, LICENSE; excludes private docs, reports, coverage and temp files. | Planned package test with `npm pack` extraction and smoke. | Planned (v0.2.0) |
| NFR-13 | Critical warnings remain visible: Blood pre-alpha, crypto/TLS unaudited, ownership checker gaps, and no external PRs to `anomalyco/blood`. | Governance test and skills content test. | Implemented (0.1.0) for docs/governance; skills content test planned. |

## 3. Out of scope

Requirements not covered by `v0.2.0`: reimplementing or fixing the Blood compiler,
auditing Blood crypto/TLS, fixing the Blood ownership checker, upstream PRs to
`anomalyco/blood`, LLM summarization or embeddings in the knowledge pipeline,
npm runtime dependencies, multi-user/network MCP servers, Windows CI, and real
npm publication as a release blocker.
