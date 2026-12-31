# Blood Super Skills · Public documentation

Public requirements, architecture, API, testing, observability, release, harness,
provenance and decision records for **Blood Super Skills**
(https://github.com/enerBydev/blood-Super-Skills), the living BloodLang
knowledge SuperSkill for AI agents.

This repository is mounted as the `docs/public` git submodule (HTTPS) of the
main repository. Every public document has one home; internal engineering
program documents live in the separate private repository
`enerBydev/blood-Super-Skills-docs-internal`.

## Status at a glance

- **Bundle version:** `0.1.0` (`VERSION`, `package.json`, `.claude-plugin/plugin.json`, `knowledge/manifest.json`).
- **Next release target:** `v0.2.0` (planned; `0.2.0` is not released yet).
- **Blood snapshot:** `v0.0.28`, `generatedAt` `2026-12-31T14:43:59.902Z`, 39 registered sources / 16 ingested sources, 491 files, 480 indexed documents, 2523 index sections, 17 official guide cards.
- **Current verification:** 89 tests (64 baseline at issue #3 close + 21 governance tests + 4 install/uninstall e2e in #4); 44/44 evals (24 routing + 20 golden QA); validation OK; deterministic index fresh; MCP stdio smoke OK (response ids/payloads only; strict stdout-purity assertion planned).
- **Not implemented yet in 0.1.0 (documented honestly as planned):** coverage thresholds, benchmark baseline, trace/report/pipeline commands, offline provenance `verify`, content `scan`, root file manifest audit, hardened read allowlist/validation, explicit skill-level untrusted-content instructions, strict stdout-purity assertion, release workflows. See [REQUIREMENTS.md](REQUIREMENTS.md) and [OBSERVABILITY.md](OBSERVABILITY.md) for per-item status.

## Contents

| Document | Scope |
| --- | --- |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Functional and non-functional requirements with verification and honest status. |
| [architecture/ARCHITECTURE.md](architecture/ARCHITECTURE.md) | Architecture goals, layers, data flows, invariants, docs federation, security model and extension points. |
| [API.md](API.md) | CLI commands, flags, exit codes and MCP stdio tools/JSON-RPC contract (current and planned hardening). |
| [TESTING.md](TESTING.md) | Test suites, commands, fixtures, current baseline and planned coverage/contract tests. |
| [OBSERVABILITY.md](OBSERVABILITY.md) | The five pillars — Monitorear, Medir, Trazar, Observar, Testear — with planned commands/artifacts and current status. |
| [HARNESSES.md](HARNESSES.md) | Supported agent harnesses, installation targets, MCP configuration and verification. |
| [PROVENANCE.md](PROVENANCE.md) | Knowledge provenance model, lock guarantees, verification and untrusted-content policy. |
| [RELEASE.md](RELEASE.md) | Versioning, release flow, branch promotion, rollback and current release state. |
| [guides/OFFLINE-INSTALL.md](guides/OFFLINE-INSTALL.md) | Copying and installing the skill on connected and air-gapped machines. |
| [guides/PUBLISHING.md](guides/PUBLISHING.md) | Publishing the skill repository, enabling sync automation and registering it as a submodule. |
| [reference/SKILL-VERSIONING.md](reference/SKILL-VERSIONING.md) | Skill and upstream versioning, lock guarantees, automated updates and rollback. |
| [adr/README.md](adr/README.md) | Architecture Decision Record index and format. |
| [FILE-MANIFEST.md](FILE-MANIFEST.md) | Complete inventory of every file in this repository. |

## Architecture Decision Records

| ADR | Decision |
| --- | --- |
| [ADR-0001](adr/ADR-0001-router-and-domain-skills.md) | Router plus domain skills with shared deterministic routing. |
| [ADR-0002](adr/ADR-0002-zero-dependency-shared-core.md) | Zero-dependency shared core for CLI and MCP. |
| [ADR-0003](adr/ADR-0003-deterministic-lexical-retrieval.md) | Deterministic lexical retrieval (BM25, no embeddings or LLM). |
| [ADR-0004](adr/ADR-0004-read-only-mcp.md) | Read-only local MCP server over stdio. |
| [ADR-0005](adr/ADR-0005-docs-federation-submodules.md) | Documentation federation with public and internal submodules. |
| [ADR-0006](adr/ADR-0006-branch-model.md) | Branch model: issue branches → develop → staging (temporary) → main. |
| [ADR-0007](adr/ADR-0007-dev-eval-loop-worktree.md) | Two-agent dev/eval loop with a worktree per issue. |
| [ADR-0008](adr/ADR-0008-provenance-untrusted-content.md) | Verified provenance and untrusted upstream content. |

## Required warnings

- **Blood is pre-alpha.** It breaks compatibility before 1.0. This skill pins a verified snapshot (**Blood `v0.0.28`**) and repeats the upstream warnings; it never raises any guarantee above the upstream sources.
- **Cryptography and TLS are unaudited.** Do not treat Blood's crypto/TLS guidance as production security assurance.
- **The ownership checker has known gaps.** Do not claim that a successful compile or check proves full ownership correctness.
- **Do not open external PRs or issues against `anomalyco/blood`.** Findings are documented locally; this project does not submit upstream changes.

## Repository rules

Every file in this repository is listed in [FILE-MANIFEST.md](FILE-MANIFEST.md).
Relative Markdown links must resolve inside this repository, and documents must
not contain pending placeholder markers or secret-like values. The main
repository audits these rules with `npm run docs:audit` (`node scripts/audit-docs.mjs`)
and `tests/governance.test.mjs`. Public docs never reference internal program
paths or credentials.
