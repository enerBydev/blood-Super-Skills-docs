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
(including automated shallow clones and Dependabot) only initialize
`docs/public` and leave the superproject clean. A plain clone can initialize
public documentation explicitly with:

```bash
git submodule update --init docs/public
```

When SSH access to the private repository is configured, initialize or update
`docs/internal` by overriding the update policy for that command:

```bash
git -c submodule.docs/internal.update=checkout submodule update --init docs/internal
```

Dependabot live verification with `update = none` succeeded on `main` commit
`3c4bcec`: the `github_actions` dynamic run `53292658331` succeeded (previous
failure `53226587413`) and opened PR #42, and the `npm_and_yarn` dynamic run
`53292658412` succeeded; earlier Dependabot failures came from recursive clones
trying to fetch the private SSH submodule and leaving `docs/public` dirty.

## Status at a glance

- **Skill/bundle version:** `0.2.1` (`VERSION`, `package.json`, `.claude-plugin/plugin.json`, `knowledge/manifest.json#bundleVersion`), released on GitHub on 2027-01-02.
- **Release state:** `v0.2.1` is **released**: annotated tag `v0.2.1` (tag object `73aee69`) points to merge commit `3c4bcec`; release workflow run `53292697572` succeeded and the release was published 2027-01-02T11:47:04Z at https://github.com/enerBydev/blood-Super-Skills/releases/tag/v0.2.1 with tarball `blood-super-skills-0.2.1.tgz` (4,805,458 B, SHA256 `f6e53f30…bd9e42`), `SHA256SUMS` (196 B, SHA256 `5f07dae6…174e8`) and `blood-super-skills-0.2.1.sbom.json` (111,226 B, SHA256 `c97fb326…d15c7`), verified with `sha256sum -c` OK; `main == develop == 3c4bcec`; staging run `53292222963` succeeded and `staging` was deleted. GitHub Pages is live at https://enerbydev.github.io/blood-Super-Skills/ (HTTP 200, docs run `53292653580`); branch protection with 9 required checks is applied on `main` and `develop`; the `enerBydev/MySuperSkills` aggregator is at commit `eb11cd5` with submodule `blood-Super-Skills` tracking branch `main` pinned to release commit `3c4bcec` (previous `7b2a758` predated this policy on `develop`); Dependabot was verified live on `main` (github_actions run `53292658331` success with PR #42 opened; npm_and_yarn run `53292658412` success). Historical release `v0.2.0` (version date 2027-01-01; published 2027-01-02) was tag/release `v0.2.0` on `0e76912` (release run `53226615584`) with tarball `blood-super-skills-0.2.0.tgz` (4,482,727 B), `SHA256SUMS` (196 B) and SBOM `blood-super-skills-0.2.0.sbom.json` (104,752 B). The npm package is **not published** (dry-run workflow only; publish run `53236039159` failed with EOTP/2FA required and `blood-super-skills` returns 404 on npm; operator action pending). See [RELEASE.md](RELEASE.md).
- **Blood snapshot:** `v0.0.30`, `generatedAt` `2027-01-02T02:55:08.864Z`, 39 registered sources / 16 ingested sources, 525 files / 4,864,726 bytes, 514 indexed documents, 2636 index sections (32,001 terms), 18 official guide cards, 6 Agent Skills, 12 core releases and 44 advisories.
- **Verification (0.2.1):** 402 tests pass with both docs submodules initialized (389 pass + 13 explicit skips without docs submodules; 395 pass + 7 explicit skips public-only); Node 20/22/24 and macOS 22 CI matrix; coverage thresholds 90/80/92 met (stored measured baseline 7492/7993 lines = 93.73%, 2744/3234 branches = 84.85%, 540/563 functions = 95.91%; runs vary around 93.75% lines / 85.02% branches / 95.93% functions) over 22 instrumented files (Node ≥22); evals 118 routing + 75 golden QA (MRR 0.879333, recall@k 1) = 193 golden cases plus 16 holdout cases (MRR 1), 209 total with holdout; `validate` OK; `verify` 525/525 files; `scan --strict` 526 files / 7 SHA-pinned allowlisted findings / 0 unresolved / 0 stale; `audit:files` 126 rows covering 126 tracked files (525 upstream files excluded and lock-verified); index fresh at 2636 sections; MCP smoke asserts strict stdout purity; package smoke verifies a tarball excludes internal docs/tests/evals/backups.
- **Implemented in 0.2.1:** the five observability pillars (`monitor`, `bench`, `trace`, `report`, `pipeline`), full offline provenance `verify`, untrusted-content `scan` with SHA-pinned allowlist and automatic allowlist healing (`tools/sync-heal.mjs` re-pins existing findings and removes obsolete entries, never auto-allows new findings), upstream core-release freshness check (`scripts/check-upstream-release.mjs` and daily `monitor.yml`), root file manifest audit, strict read allowlist and CLI/MCP contract validation, `doctor`, hardened installer and MCP registration for OpenCode/Claude Code/Codex/Cursor, golden/holdout eval harness with versioned baselines, routing `context_gate` for foreign tech stacks, 13 CI/security/release workflows with workflow dispatch and best-effort auto-merge in `blood-sync.yml`, docs federation audit and CI, Dependabot private-submodule skip policy (verified live on `main` commit `3c4bcec`, run `53292658331` success and PR #42 opened). See [REQUIREMENTS.md](REQUIREMENTS.md) for the item-by-item verification matrix.

## Contents

| Document | Scope |
| --- | --- |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Functional and non-functional requirements with verification and honest status. |
| [architecture/ARCHITECTURE.md](architecture/ARCHITECTURE.md) | Architecture goals, layers, data flows, invariants, observability, security model, CI matrix and docs federation. |
| [API.md](API.md) | CLI commands, flags, bounds, exit codes and MCP stdio tools/JSON-RPC contract. |
| [TESTING.md](TESTING.md) | Test suites, commands, CI matrix, coverage gate, eval datasets, baseline and package smoke. |
| [OBSERVABILITY.md](OBSERVABILITY.md) | The five pillars — Monitorear, Medir, Trazar, Observar, Testear — with real commands, artifacts, exit codes and verified sample output. |
| [HARNESSES.md](HARNESSES.md) | Supported agent harnesses, installer, MCP registration, backups, dry-run and verification. |
| [PROVENANCE.md](PROVENANCE.md) | Knowledge provenance model, lock guarantees, `verify`, `scan` allowlist, auto-heal policy, untrusted-content policy and file manifest audit. |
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

- **Blood is pre-alpha.** It breaks compatibility before 1.0. This skill pins a verified snapshot (**Blood `v0.0.30`**) and repeats the upstream warnings; it never raises any guarantee above the upstream sources.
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
