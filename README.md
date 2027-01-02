# Blood Super Skills · Public documentation

Public requirements, architecture, API, testing, observability, release, harness,
provenance and decision records for **Blood Super Skills**
(https://github.com/enerBydev/blood-Super-Skills), the living BloodLang
knowledge SuperSkill for AI agents.

This repository is mounted as the `docs/public` git submodule (HTTPS) of the
main repository. Every public document has one home; internal engineering
program documents live in the separate private repository
`enerBydev/blood-Super-Skills-docs-internal`.

## Cloning

Recursive clones fetch the public documentation without requiring private
credentials:

```bash
git clone --recurse-submodules https://github.com/enerBydev/blood-Super-Skills.git
git submodule update --init --recursive   # existing checkout
```

The optional private documentation repository is skipped by default: the main
repository's `.gitmodules` sets `update = none` for it, so recursive clones
(including automated shallow clones) only initialize `docs/public` and leave the
superproject clean. A plain clone can initialize public documentation explicitly
with:

```bash
git submodule update --init docs/public
```

## Status at a glance

- **Skill/bundle version:** `0.2.0` (`VERSION`, `package.json`, `.claude-plugin/plugin.json`, `knowledge/manifest.json#bundleVersion`).
- **Release state:** `v0.2.0` is the release candidate version in the repository; the orchestrator promotes `develop → staging → main`, tags `v0.2.0` and runs the tag-triggered release workflow that publishes the GitHub Release (tarball, `SHA256SUMS`, SBOM). The npm package is **not published** (dry-run workflow only; real publish requires `NPM_TOKEN`). See [RELEASE.md](RELEASE.md).
- **Blood snapshot:** `v0.0.28`, `generatedAt` `2026-12-31T14:43:59.902Z`, 39 registered sources / 16 ingested sources, 491 files / 4,562,846 bytes, 480 indexed documents, 2530 index sections (30,177 terms), 17 official guide cards, 6 Agent Skills.
- **Verification (0.2.0):** 367 tests pass with both docs submodules initialized (354 pass + 13 explicit skips without docs submodules; 360 pass + 7 explicit skips public-only); Node 20/22/24 and macOS 22 CI matrix; coverage thresholds 90/79/92 met (observed ~93.4–93.6% lines / ~84.4–84.7% branches / ~95.8% functions across runs; stored baseline counts unchanged) over 20 instrumented files (Node ≥22); evals 109 routing + 75 golden QA (MRR 0.876889, recall@k 1) = 184 golden cases plus 16 holdout cases (MRR 1); `validate` OK; `verify` 491/491 files; `scan --strict` 492 files / 6 SHA-pinned allowlisted findings / 0 unresolved / 0 stale; `audit:files` 123 rows covering 123 tracked files (491 upstream files excluded and lock-verified); index fresh at 2530 sections; MCP smoke asserts strict stdout purity; package smoke verifies a 567-file tarball (~4.48 MB) excludes internal docs/tests/evals/backups.
- **Implemented in 0.2.0:** the five observability pillars (`monitor`, `bench`, `trace`, `report`, `pipeline`), full offline provenance `verify`, untrusted-content `scan` with SHA-pinned allowlist, root file manifest audit, strict read allowlist and CLI/MCP contract validation, `doctor`, hardened installer and MCP registration for OpenCode/Claude Code/Codex/Cursor, golden/holdout eval harness with versioned baselines, 13 CI/security/release workflows, docs federation audit. See [REQUIREMENTS.md](REQUIREMENTS.md) for the item-by-item verification matrix.

## Contents

| Document | Scope |
| --- | --- |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Functional and non-functional requirements with verification and honest status. |
| [architecture/ARCHITECTURE.md](architecture/ARCHITECTURE.md) | Architecture goals, layers, data flows, invariants, observability, security model, CI matrix and docs federation. |
| [API.md](API.md) | CLI commands, flags, bounds, exit codes and MCP stdio tools/JSON-RPC contract. |
| [TESTING.md](TESTING.md) | Test suites, commands, CI matrix, coverage gate, eval datasets, baseline and package smoke. |
| [OBSERVABILITY.md](OBSERVABILITY.md) | The five pillars — Monitorear, Medir, Trazar, Observar, Testear — with real commands, artifacts, exit codes and verified sample output. |
| [HARNESSES.md](HARNESSES.md) | Supported agent harnesses, installer, MCP registration, backups, dry-run and verification. |
| [PROVENANCE.md](PROVENANCE.md) | Knowledge provenance model, lock guarantees, `verify`, `scan` allowlist, untrusted-content policy and file manifest audit. |
| [RELEASE.md](RELEASE.md) | Versioning, branch promotion, CI required checks, release workflow artifacts, rollback and current release state. |
| [guides/OFFLINE-INSTALL.md](guides/OFFLINE-INSTALL.md) | Copying and installing the skill on connected and air-gapped machines. |
| [guides/PUBLISHING.md](guides/PUBLISHING.md) | Publishing the skill repository, enabling sync/Pages automation and registering it as a submodule. |
| [reference/SKILL-VERSIONING.md](reference/SKILL-VERSIONING.md) | Skill and upstream versioning, pins, eval baseline schema, automated updates and rollback. |
| [adr/README.md](adr/README.md) | Architecture Decision Record index and format. |
| [FILE-MANIFEST.md](FILE-MANIFEST.md) | Complete inventory of every file in this repository. |

## Architecture Decision Records

| ADR | Decision |
| --- | --- |
| [ADR-0001](adr/ADR-0001-router-and-domain-skills.md) | Router plus domain skills with shared deterministic routing. |
| [ADR-0002](adr/ADR-0002-zero-dependency-shared-core.md) | Zero-dependency shared core for CLI and MCP. |
| [ADR-0003](adr/ADR-0003-deterministic-lexical-retrieval.md) | Deterministic lexical retrieval (BM25, no embeddings or LLM). |
| [ADR-0004](adr/ADR-0004-read-only-mcp.md) | Read-only local MCP server with strict validation and read allowlist. |
| [ADR-0005](adr/ADR-0005-docs-federation-submodules.md) | Documentation federation with public and internal submodules. |
| [ADR-0006](adr/ADR-0006-branch-model.md) | Branch model: issue branches → develop → staging (temporary) → main. |
| [ADR-0007](adr/ADR-0007-dev-eval-loop-worktree.md) | Two-agent dev/eval loop with a worktree per issue. |
| [ADR-0008](adr/ADR-0008-provenance-untrusted-content.md) | Verified provenance and untrusted upstream content. |
| [ADR-0009](adr/ADR-0009-observability-five-pillars.md) | Observability of five pillars with deterministic artifacts and redaction. |
| [ADR-0010](adr/ADR-0010-provenance-scan-file-manifest.md) | Offline provenance verification, SHA-pinned scan allowlist and root file manifest audit. |
| [ADR-0011](adr/ADR-0011-ci-release-topology.md) | CI matrix, PR policy, temporary staging promotion and tag-triggered release engineering. |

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
