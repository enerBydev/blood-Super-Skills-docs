# File manifest

Inventory of every file tracked in the public documentation repository. Every
listed path must exist and every other file in the repository must be listed
here, including this manifest.

| File | Purpose |
| --- | --- |
| `README.md` | Repository overview, status summary, document index, ADR index, warnings and rules. |
| `FILE-MANIFEST.md` | Complete inventory of repository files. |
| `REQUIREMENTS.md` | Functional and non-functional requirements with verification and honest status. |
| `API.md` | CLI commands and flags, MCP stdio tools, JSON-RPC contract, current limitations and planned hardening. |
| `TESTING.md` | Current test suites, commands, baseline, strategy and planned test work. |
| `OBSERVABILITY.md` | Five observability pillars with planned commands/artifacts and current status. |
| `HARNESSES.md` | Supported agent harnesses, installer behavior, MCP registration and verification. |
| `PROVENANCE.md` | Source snapshot, lock guarantees, verification, untrusted content policy and licenses. |
| `RELEASE.md` | Versioning, branch promotion, release workflow, checklist, rollback and current state. |
| `architecture/ARCHITECTURE.md` | Architecture goals, layers, data flows, docs federation, invariants, security model and extension points. |
| `guides/OFFLINE-INSTALL.md` | Offline and air-gapped installation procedure. |
| `guides/PUBLISHING.md` | Publishing, automation setup and submodule registration. |
| `reference/SKILL-VERSIONING.md` | Versioning, pinning, update and rollback semantics. |
| `adr/README.md` | Architecture Decision Record index and format. |
| `adr/ADR-0001-router-and-domain-skills.md` | ADR: router plus domain skills with shared deterministic routing. |
| `adr/ADR-0002-zero-dependency-shared-core.md` | ADR: zero-dependency shared core for CLI and MCP. |
| `adr/ADR-0003-deterministic-lexical-retrieval.md` | ADR: deterministic lexical retrieval without embeddings. |
| `adr/ADR-0004-read-only-mcp.md` | ADR: read-only local MCP server. |
| `adr/ADR-0005-docs-federation-submodules.md` | ADR: documentation federation with public and internal submodules. |
| `adr/ADR-0006-branch-model.md` | ADR: branch model main, develop and temporary staging. |
| `adr/ADR-0007-dev-eval-loop-worktree.md` | ADR: two-agent dev/eval loop with a worktree per issue. |
| `adr/ADR-0008-provenance-untrusted-content.md` | ADR: verifiable provenance and untrusted upstream content. |
