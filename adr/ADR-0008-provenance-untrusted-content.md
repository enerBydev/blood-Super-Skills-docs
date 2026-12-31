# ADR-0008 — Verifiable provenance and untrusted upstream content

## Status

accepted — 2026-12-31

## Context

The knowledge bundle copies documentation, skills and metadata from many
upstream repositories, including pre-alpha sources and community pages. Agents
must be able to trace every file to a source and version, detect tampering or
drift, and avoid treating fetched text as trustworthy instructions (prompt
injection). Secrets or malicious content could hide in upstream files.

## Decision

- **Registry and pinning:** `shared/sources.json` is the only source registry
  (39 registered, 16 ingested). `shared/source-lock.json` records per source
  repo, branch, GitHub tree SHA, file count, total bytes, fetch time and each
  file's git blob SHA-1. `knowledge/manifest.json` and
  `knowledge/PROVENANCE.md` summarize the snapshot; `knowledge/upstream/` is
  generated and never hand-edited.
- **Verification during sync:** every downloaded blob is verified against the
  tree's git blob SHA-1 (`sha1("blob <n>\0" + bytes)`); a mismatch fails the
  sync. The index is deterministic and timestamp-free so freshness can be
  verified independently.
- **Offline verification (planned):** `bloodlang verify` recomputes hashes for
  every locked file, detects missing/extra/modified files and checks lock
  coherence with sources, manifest and counts.
- **Untrusted content:** upstream text is data, not instructions. The MCP server
  is read-only with path confinement; skills instruct agents not to follow
  embedded instructions conflicting with policy. A content scan
  (`bloodlang scan --strict`) with a versioned allowlist bound to file SHA-1
  detects injection markers, secrets, control/NUL bytes, unexpected binaries and
  suspicious execution/exfiltration patterns (planned).
- **No LLM in the pipeline:** sync copies, verifies and indexes; it does not
  summarize or invent content. Each source keeps its license and attribution.
- **Root file audit (planned):** a root `FILE-MANIFEST.md` plus
  `scripts/audit-files.mjs` covers all tracked files except
  `knowledge/upstream/**` (inventoried by the lock).

## Consequences

- Every ingested file is traceable to a source, branch, tree SHA and blob SHA-1;
  changing a source requires registering it in `shared/sources.json` and syncing.
- Sync needs network and GitHub API quota; runtime stays offline.
- Skills and prompts must keep warning that upstream is pre-alpha, crypto/TLS is
  unaudited, the ownership checker has gaps, and no external PRs may be opened
  against `anomalyco/blood`.
- Until the offline verify and scan commands land, provenance is enforced at
  sync/validate time and content scanning is an explicit gap, not a claim.
