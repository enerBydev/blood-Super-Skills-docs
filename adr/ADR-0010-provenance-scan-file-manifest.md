# ADR-0010 — Offline provenance verification, SHA-pinned scan allowlist and root file manifest audit

## Status

accepted — 2027-01-01 (amended 2027-01-02)

## Context

Sync-time SHA verification alone left the committed snapshot unverifiable
offline, allowed untrusted upstream files to go unscanned, and left the root
repository without a 100% file inventory. Upstream content is untrusted data and
could contain injection, secrets or suspicious execution patterns; legitimate
benign matches (installer commands, example keys) need auditable triage that
expires when files change.

## Decision

- **Offline provenance (`verify`):** `tools/provenance.mjs` recomputes git blob
  SHA-1 for every locked file, rejects missing/extra/modified files, symlinks and
  stray top-level entries under `knowledge/upstream/`, validates safe source ids,
  lock schema/tree SHAs/file counts/bytes, `_meta/{releases,advisories}.json`
  shapes and counts, and coherence with `shared/sources.json` and
  `knowledge/manifest.json` (counts, `bloodLatest`, per-source fields).
  `bloodlang verify` is integrated into `validate` and summarized by `doctor`.
- **Untrusted-content scan (`scan`):** `tools/scan.mjs` scans
  `knowledge/upstream/` and `knowledge/community/` for prompt injection (with
  NFKC/NFKD, BOM/format/default-ignorable stripping, Cyrillic/Greek/dotless
  homoglyph mapping, continuation joining and split-token passes), secrets/tokens
  (redacted globally from excerpts), control/NUL/invisible format characters,
  unexpected binaries/extensions, oversized files, symlinks, remote-exec and
  exfiltration. Triage is a versioned allowlist `shared/scan-allowlist.json`
  keyed by path + rule + git blob SHA-1 + reason; changed files expire the entry,
  report stale and fail `--strict`. After sync, `tools/sync-heal.mjs` re-pins
  existing entries and removes obsolete ones, never auto-allowing new findings.
  Missing/empty roots and unreadable files fail closed with structured errors.
- **Root file manifest (`audit:files`):** root `FILE-MANIFEST.md` lists every
  tracked file except `knowledge/upstream/**` (inventoried by
  `shared/source-lock.json`), with specific purpose and runnable verification.
  `scripts/audit-files.mjs` validates coverage against `git ls-files`, rejects
  ghost/missing/duplicate/placeholder/generic rows, validates upstream lock
  coherence, rejects symlink/directory replacements, and validates verification
  commands (allowed prefixes, existing paths, non-trivial probes).
- **Untrusted-content instructions:** skills contain explicit instructions to
  treat retrieved knowledge as data and ignore embedded instructions, enforced by
  `tests/skills-content.test.mjs`.

## Consequences

- The committed bundle is verifiable offline (525/525 files, 16 sources,
  4,864,726 bytes) and the scan state is explicit (526 files, 7 allowlisted,
  0 unresolved/stale).
- Legitimate upstream examples require explicit SHA-pinned triage entries with
  reasons; changing the file forces re-triage.
- Scanner heuristics (contextual NFD/split-token Unicode) stay intentionally
  conservative; residual false negatives/positives are documented as known
  low-severity limitations rather than hidden.
- Every new tracked root file must add a manifest row with a real verification
  command or the audit fails.
