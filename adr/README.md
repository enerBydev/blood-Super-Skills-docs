# Architecture Decision Records

This directory holds Architecture Decision Records (ADRs) for Blood Super Skills.
Each record captures one accepted decision, its context and its consequences.

## Format

- File name: `NNNN-short-title.md`, where `NNNN` is a zero-padded sequence number.
- Required sections: **Status**, **Context**, **Decision**, **Consequences**.
- Status values: `proposed`, `accepted`, `superseded by NNNN`, `deprecated`.
- Superseded records stay in place and link to the replacement record.
- Every ADR is listed in this index and in [FILE-MANIFEST.md](../FILE-MANIFEST.md).

## Current records

| ADR | Title | Status | Date |
| --- | --- | --- | --- |
| [ADR-0001](ADR-0001-router-and-domain-skills.md) | Router and domain skills with shared deterministic routing | accepted | 2026-12-31 (amended 2027-01-02) |
| [ADR-0002](ADR-0002-zero-dependency-shared-core.md) | Zero-dependency shared core for CLI and MCP | accepted | 2026-12-31 (amended 2027-01-02) |
| [ADR-0003](ADR-0003-deterministic-lexical-retrieval.md) | Deterministic lexical retrieval without embeddings | accepted | 2026-12-31 (amended 2027-01-02) |
| [ADR-0004](ADR-0004-read-only-mcp.md) | Read-only local MCP server with strict validation and allowlist | accepted | 2027-01-01 (amended 2027-01-02) |
| [ADR-0005](ADR-0005-docs-federation-submodules.md) | Documentation federation with public and internal submodules | accepted | 2026-12-31 (amended 2027-01-02) |
| [ADR-0006](ADR-0006-branch-model.md) | Branch model main, develop and temporary staging | accepted | 2026-12-31 (amended 2027-01-02) |
| [ADR-0007](ADR-0007-dev-eval-loop-worktree.md) | Two-agent dev/eval loop with a worktree per issue | accepted | 2026-12-31 (amended 2027-01-02) |
| [ADR-0008](ADR-0008-provenance-untrusted-content.md) | Verifiable provenance and untrusted upstream content | accepted | 2027-01-01 (amended 2027-01-02) |
| [ADR-0009](ADR-0009-observability-five-pillars.md) | Observability of five pillars with deterministic artifacts and redaction | accepted | 2027-01-01 |
| [ADR-0010](ADR-0010-provenance-scan-file-manifest.md) | Offline provenance verification, SHA-pinned scan allowlist and root file manifest audit | accepted | 2027-01-01 (amended 2027-01-02) |
| [ADR-0011](ADR-0011-ci-release-topology.md) | CI matrix, PR policy, temporary staging promotion and tag-triggered release engineering | accepted | 2027-01-01 (amended 2027-01-02) |

## Related documents

- [Architecture](../architecture/ARCHITECTURE.md)
- [Requirements](../REQUIREMENTS.md)
- [API](../API.md)
- [Testing](../TESTING.md)
- [Observability](../OBSERVABILITY.md)
- [Release](../RELEASE.md)
- [Provenance](../PROVENANCE.md)
- [Harnesses](../HARNESSES.md)
