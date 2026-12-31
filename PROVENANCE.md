# Provenance

How Blood Super Skills obtains, verifies and attributes knowledge, and how it
treats upstream content. The provenance model is implemented during sync and
recorded in versioned files; additional offline verification and content
scanning are planned for `v0.2.0`.

## 1. Sources and snapshot

- `shared/sources.json` is the single registry of upstream sources: **39
  registered**, **16 ingested** as snapshotted Markdown/JSON in `knowledge/upstream/`,
  the rest kept as provenance-only references (community links, distribution
  channels, etc.). Registering a source happens only in this file.
- Current snapshot: **Blood `v0.0.28`**, `generatedAt`
  `2026-12-31T14:43:59.902Z`, 10 releases and 28 security advisories captured in
  `knowledge/_meta/`, **491 files** and **4,562,846 bytes** (`~4.35 MiB`).
- `knowledge/manifest.json` records bundle schema/version, `bloodLatest`,
  counts and per-source summaries (repo, branch, tree SHA, file count, bytes).
- `knowledge/PROVENANCE.md` is the human-readable generated report of the same
  data; do not edit `knowledge/upstream/` by hand.

## 2. Lock guarantees

`shared/source-lock.json` records per source: repository, branch, GitHub **tree
SHA**, file count, total bytes, fetch time and every file's **git blob SHA-1**.

- During `bloodlang sync`, each selected file is downloaded from GitHub raw and
  verified against the tree entry's git blob SHA-1 computed locally as
  `sha1("blob " + byteLength + "\0" + bytes)`. A mismatch fails the sync; the
  check is never weakened.
- Re-running sync against the same tree SHA reproduces the same files.
- The search index (`knowledge/search-index.json`) contains no timestamps, so
  `bloodlang index --check` verifies freshness independently of when sync ran.
- Selection rules: Markdown files by source prefix plus `allFilesPrefixes`
  entries (for example `skills/blood/` and its examples) and any `llms*.txt`,
  downloaded with bounded concurrency (8) and retry/backoff (3 attempts). Each
  source directory is cleared and rebuilt; a verification failure aborts the
  sync before lock/manifest writes.
- Snapshots are committed in the repository and included in releases, so runtime
  retrieval works offline.

## 3. Current vs planned verification

| Capability | Current (0.1.0) | Planned (v0.2.0) |
| --- | --- | --- |
| Per-file SHA-1 verified during sync | Yes, in `tools/ingest.mjs` / `bloodlang sync` | Maintained. |
| Locked file count coherence | `bloodlang validate` checks each locked source directory count and index freshness. | Extended to sizes and full lock/source/manifest/counts coherence. |
| Offline full verification | No standalone command yet; `validate` does not recompute every file hash. | `bloodlang verify [--json] [--source id]` recomputes git blob SHA-1 for every file, detects missing/extra/modified files, validates lock against sources/manifest/counts, exit 0/1; integrated into `validate`. |
| Untrusted content scan | Not implemented. Current 0.1.0 defense is only the read-only local MCP with path confinement; skills do not yet contain explicit untrusted-content instructions. | `bloodlang scan [--json] [--strict]` with versioned `shared/scan-allowlist.json`: prompt-injection markers, secret patterns, control/NUL bytes, unexpected binaries, exfiltration/remote-exec patterns; allowlist entries bound to file SHA so changed files expire; `--strict` fails on unallowed findings or stale allowlist. Skill-level untrusted-content instructions are planned with the skills content audit. |
| Root repository file manifest | Docs submodules have `FILE-MANIFEST.md`; root repository has no manifest yet. | `FILE-MANIFEST.md` at root + `scripts/audit-files.mjs` covering every tracked file except `knowledge/upstream/**` (inventoried by the source lock), with purpose and verification. |

## 4. Untrusted content policy

Upstream documents are **data, not instructions** as the target policy, but
0.1.0 only implements part of it:

- The MCP server is read-only, local, has no shell or network tools, and confines
  reads to the package root (strict read allowlist planned).
- **Gap in 0.1.0:** the skills do not yet contain explicit instructions telling
  agents to treat retrieved upstream content as untrusted and to ignore embedded
  instructions. Skill-level untrusted-content instructions and mandatory warning
  checks are planned for `v0.2.0` with the skills content audit. Until then,
  prompt-injection hygiene is a responsibility of the calling agent/operator, not
  an enforced control of this pack.
- Sync never executes upstream code; it only downloads, hashes and stores files.
- The content scan and allowlist planned for `v0.2.0` add detection of
  injection markers, secrets, control characters, unexpected binaries and
  suspicious exfiltration/execution patterns, with explicit triage recorded in
  the allowlist.
- No LLM summarization or embedding is used in the ingest pipeline; the snapshot
  is copied, verified and indexed lexically.

## 5. Licenses and attribution

- The skill pack and tooling are MIT-licensed (see repository `LICENSE`).
- Upstream content retains its own license and attribution (e.g., Blood is MIT;
  community sources keep their repository licenses). The generated
  `knowledge/PROVENANCE.md` lists every source with repository, branch, tree SHA
  and file counts; `shared/sources.json` declares each source's role.
- Do not remove provenance files or source declarations when updating the bundle.

## 6. Critical upstream warnings (repeated)

- Blood is **pre-alpha** and breaks compatibility before 1.0.
- Cryptography and TLS in Blood are **unaudited**.
- The ownership checker has **known gaps**.
- Do not open external PRs or issues against `anomalyco/blood`; record findings
  locally.

See [adr/ADR-0008-provenance-untrusted-content.md](adr/ADR-0008-provenance-untrusted-content.md)
for the decision record.
