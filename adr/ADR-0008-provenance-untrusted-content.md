# ADR-0008 — Verifiable provenance and untrusted upstream content

## Status

accepted — 2027-01-01 (amended 2027-01-02; full controls implemented in 0.2.0, hardened in 0.2.1)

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
  `knowledge/PROVENANCE.md` summarize the snapshot (525 files, 4,864,726 bytes,
  Blood `v0.0.30`, 12 core releases, 44 advisories);
  `knowledge/upstream/` is generated and never hand-edited.
- **Verification during sync:** every downloaded blob is verified against the
  tree's git blob SHA-1 (`sha1("blob <n>\0" + bytes)`); a mismatch fails the
  sync. The index is deterministic and timestamp-free so freshness can be
  verified independently.
- **Offline verification:** `bloodlang verify` recomputes hashes for every locked
  file, detects missing/extra/modified files and symlinks, rejects stray
  top-level upstream entries, validates safe source ids and `_meta` arrays, and
  checks lock/sources/manifest/counts coherence; integrated into `validate`.
- **Untrusted content:** upstream text is data, not instructions. Skills contain
  explicit instructions and warnings (`tests/skills-content.test.mjs`); MCP and
  CLI reads are read-only and restricted to the strict allowlist; `bloodlang
  scan --strict` detects injection markers, secrets, control/NUL/invisible
  characters, unexpected binaries/symlinks, remote-exec and exfiltration, with a
  versioned allowlist bound to file SHA-1 that expires on change (526 scanned
  files, 7 benign allowlisted findings, 0 unresolved/stale). After sync,
  `tools/sync-heal.mjs` re-pins existing `(path, rule)` entries and removes
  obsolete entries, never auto-allowing new findings. Known low-severity limits
  (contextual NFD/split-token Unicode, sanitizer over-redaction, conservative
  TOML subset) are documented.
- **No LLM in the pipeline:** sync copies, verifies and indexes; it does not
  summarize or invent content. Each source keeps its license and attribution.
- **Root file audit:** root `FILE-MANIFEST.md` plus `scripts/audit-files.mjs`
  covers all tracked files except `knowledge/upstream/**` (inventoried by the
  lock), with specific purposes and runnable verification (126 rows / 126 files).

## Consequences

- Every ingested file is traceable to a source, branch, tree SHA and blob SHA-1;
  changing a source requires registering it in `shared/sources.json` and syncing.
- Sync needs network and GitHub API quota; runtime and all verification/scanning
  stay offline.
- Skills and prompts keep warning that upstream is pre-alpha, crypto/TLS is
  unaudited, the ownership checker has gaps, and no external PRs may be opened
  against `anomalyco/blood`.
- Residual scanner heuristic limits (contextual NFD/split-token Unicode) are
  documented as known low-severity limitations.
