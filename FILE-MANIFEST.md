# File manifest

Inventory of every file tracked in the public documentation repository. Every
listed path must exist and every other file in the repository must be listed
here, including this manifest.

| File | Purpose |
| --- | --- |
| `README.md` | Repository overview, cloning/update override instructions, v0.2.1 status summary, document index, ADR index, warnings and rules. |
| `FILE-MANIFEST.md` | Complete inventory of repository files. |
| `REQUIREMENTS.md` | Functional and non-functional requirements with verification and implemented 0.2.1 status. |
| `API.md` | CLI commands, flags, bounds, exit codes and MCP stdio tools/JSON-RPC contract. |
| `TESTING.md` | Test suites, CI matrix, coverage gate, eval harness, baselines and package smoke. |
| `OBSERVABILITY.md` | Five observability pillars with real commands, artifacts, exit codes, bench policy and redaction. |
| `HARNESSES.md` | Supported agent harnesses, installer, MCP registration, backups, dry-run and verification. |
| `PROVENANCE.md` | Source snapshot, lock guarantees, verify, scan allowlist, allowlist auto-heal, untrusted-content policy and manifest audit. |
| `RELEASE.md` | Versioning, branch promotion, CI required checks, release workflow artifacts, npm policy, Pages, Dependabot policy and release state. |
| `architecture/ARCHITECTURE.md` | Architecture goals, layers, data flows, observability, security gates, CI matrix, docs federation and invariants. |
| `guides/OFFLINE-INSTALL.md` | Offline and air-gapped installation, recursive clone note, MCP setup and offline verification. |
| `guides/PUBLISHING.md` | Publishing, automation permissions, Pages, branch protection, submodule registration and release flow. |
| `reference/SKILL-VERSIONING.md` | Versioning, pins, eval baseline schema 2, update automation and rollback semantics. |
| `adr/README.md` | Architecture Decision Record index and format. |
| `adr/ADR-0001-router-and-domain-skills.md` | ADR: router plus domain skills with shared deterministic routing. |
| `adr/ADR-0002-zero-dependency-shared-core.md` | ADR: zero-dependency shared core for CLI and MCP. |
| `adr/ADR-0003-deterministic-lexical-retrieval.md` | ADR: deterministic lexical retrieval without embeddings. |
| `adr/ADR-0004-read-only-mcp.md` | ADR: read-only local MCP server with strict validation and allowlist. |
| `adr/ADR-0005-docs-federation-submodules.md` | ADR: documentation federation with public and internal submodules. |
| `adr/ADR-0006-branch-model.md` | ADR: branch model main, develop and temporary staging, release merge commit and develop alignment. |
| `adr/ADR-0007-dev-eval-loop-worktree.md` | ADR: two-agent dev/eval loop with a worktree per issue. |
| `adr/ADR-0008-provenance-untrusted-content.md` | ADR: verifiable provenance and untrusted upstream content. |
| `adr/ADR-0009-observability-five-pillars.md` | ADR: observability of five pillars with deterministic artifacts and redaction. |
| `adr/ADR-0010-provenance-scan-file-manifest.md` | ADR: offline provenance verification, SHA-pinned scan allowlist and root manifest audit. |
| `adr/ADR-0011-ci-release-topology.md` | ADR: CI matrix, PR policy, temporary staging promotion, tag-triggered release engineering and Dependabot skip policy. |
