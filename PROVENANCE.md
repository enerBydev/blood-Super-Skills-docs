# Provenance

How Blood Super Skills obtains, verifies and attributes knowledge, and how it
treats upstream content. All controls below are implemented and verifiable in
`0.2.1` (released 2027-01-02: tag/release `v0.2.1` on `3c4bcec`, run `53292697572`; `0.2.0` historical); nothing in this document is planned-only.

## 1. Sources and snapshot

- `shared/sources.json` is the single registry of upstream sources: **39
  registered**, **16 ingested** as snapshotted Markdown/JSON in `knowledge/upstream/`,
  the rest kept as provenance-only references (community links, distribution
  channels, etc.). Registering a source happens only in this file.
- Current snapshot: **Blood `v0.0.30`**, `generatedAt`
  `2027-01-02T02:55:08.864Z`, 12 core releases and 44 security advisories captured in
  `knowledge/_meta/`, **525 files** and **4,864,726 bytes** (`~4.64 MiB`).
- `knowledge/manifest.json` records bundle schema/version (`0.2.1`), `bloodLatest`,
  counts and per-source summaries (repo, branch, tree SHA, file count, bytes).
- `knowledge/PROVENANCE.md` is the human-readable generated report of the same
  data; do not edit `knowledge/upstream/` by hand.
- Releases metadata (`knowledge/_meta/releases.json` and `bloodLatest`) keeps
  only core `vX.Y.Z` releases after paginating `releases?per_page=100`;
  satellite or draft/prerelease tags are filtered out.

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
- After sync, `bloodlang sync` runs `tools/sync-heal.mjs` against
  `shared/scan-allowlist.json`: existing `(path, rule)` entries are re-pinned to
  the current git blob SHA when the finding still exists, entries whose finding
  disappeared are removed, and new findings are **never** auto-allowed (they
  stay unresolved and fail `scan --strict` for human triage). The script can be
  run manually with `node tools/sync-heal.mjs [--root <dir>] [--dry-run] [--json]`.
- Snapshots are committed in the repository and included in releases, so runtime
  retrieval works offline.

## 3. Offline verification (`verify`)

`bloodlang verify [--json] [--source <id>] [--root <dir>]` (also invoked by
`validate` and summarized by `bloodlang doctor --json`) recomputes the git blob
SHA-1 of every locked upstream file and validates:

- every file in `shared/source-lock.json` exists with matching blob SHA-1,
  byte length and declared counts; missing, extra, modified (including
  same-size tampering), symlinked or non-regular entries fail;
- `knowledge/upstream/` top-level entries contain only registered source-id
  directories (no stray top-level files/dirs/symlinks);
- source ids are safe path components (`^[a-z0-9][a-z0-9-]{0,63}$`) and never
  escape `knowledge/upstream/`;
- lock schema/tree SHAs/file counts/bytes are valid and coherent with
  `shared/sources.json`, `knowledge/manifest.json` (counts, `bloodLatest`,
  per-source fields) and `knowledge/_meta/{releases,advisories}.json` (arrays
  shaped correctly, latest tag and manifest counts exact);
- unreadable files/lock/manifest inputs produce structured, fail-closed errors
  rather than silent partial results;
- `--source <id>` scopes filesystem checks to one source; unknown sources fail.

Verified output on the 0.2.1 snapshot:

```
$ node tools/cli.mjs verify
verified 16 sources, 525/525 files, 4864726 bytes
$ node tools/cli.mjs verify --json
{ "ok": true, "summary": { "sources": 16, "sourcesOk": 16, "filesLocked": 525, "filesVerified": 525, "bytesVerified": 4864726 }, ... }
```

Exit codes: 0 verified, 1 failures, 2 usage.

## 4. Untrusted-content scan (`scan`)

`bloodlang scan [--json] [--strict] [--root <dir>]` scans
`knowledge/upstream/` and `knowledge/community/` for:

- prompt-injection markers (normalized NFKC/NFKD, BOM/format/zero-width and
  default-ignorable characters stripped, Cyrillic/Greek/dotless homoglyphs
  mapped, backslash continuations joined, split-token pass across line breaks;
  ordinary combining marks are flagged only when the line normalizes into a
  prompt-injection match so legitimate NFD Latin accents stay clean);
- private keys, AWS access keys, GitHub tokens, OpenAI keys, JWTs and generic
  secret assignments; secrets are redacted globally in every excerpt;
- NUL/control/invisible format characters (invisible format chars also flagged as
  `control-char`);
- unexpected binaries/extensions, oversized files and symlinks;
- remote execution (path-qualified/wrapped interpreters incl. `/usr/bin/env`,
  `/usr/local/bin/env`, `sudo -u`, `busybox`, `xargs`, `"$SHELL"`, `sh -c`/
  `eval`/`source` substitutions, multiline continuations, PowerShell
  `iex(iwr ...)`) and exfiltration patterns.

Triage lives in `shared/scan-allowlist.json`: each entry is keyed by
`path` + `rule` + git blob SHA-1 `fileSha` + `reason`. If the file changes, the
entry no longer matches: the finding becomes unresolved, the entry is reported
stale, and `--strict` fails until `tools/sync-heal.mjs` re-pins an existing
key or a human reviews new findings. Missing/empty roots and unreadable
files/dirs fail closed with structured errors and non-zero exit. The 0.2.1
snapshot has **526 files scanned, 7 allowlisted findings, 0 unresolved, 0
stale**:

| File | Rule | Triage reason |
| --- | --- | --- |
| `knowledge/community/2026-12-30-ecosystem-sources-dossier.md` | `remote-exec` | Human dossier documents the official blood-lang.org POSIX installer command; prose example, not executed. |
| `knowledge/upstream/blood-core/README.md` | `remote-exec` | Official Blood upstream README documents its own installer; snapshot is read-only data. |
| `knowledge/upstream/blood-core/pkg/s3/README.md` | `secret-aws-key` | AWS documentation placeholder example access key in the S3 usage example; not a real credential. |
| `knowledge/upstream/blood-core/pkg/s3/sigv4/README.md` | `secret-aws-key` | AWS documentation placeholder example access key in an S3 SigV4 example; not a real credential. |
| `knowledge/upstream/bloodshot/README.md` | `remote-exec` | Official Bloodshot upstream README documents its signed installer; read-only data. |
| `knowledge/upstream/bloodshot/changelog/0.1.1.md` | `remote-exec` | Bloodshot changelog entry describing the signed installer; read-only data. |
| `knowledge/upstream/bloodshot/docs/setup.md` | `remote-exec` | Bloodshot setup guide documents the signed installer; read-only data. |

```
$ node tools/cli.mjs scan --strict
[allowed] knowledge/community/2026-12-30-ecosystem-sources-dossier.md:181 remote-exec — ...
...
scan: 526 files, 7 findings (7 allowed, 0 unresolved), 0 stale allowlist, 0 invalid -> OK
```

Exit codes: 0 clean (or allowed with `--strict`), 1 unresolved/stale/invalid
findings or errors, 2 usage.

Known low-severity limits: contextual NFD/split-token combinations and exotic
Unicode remain heuristic; accepted and documented.

## 5. Root file manifest audit (`audit:files`)

Root `FILE-MANIFEST.md` covers 100% of tracked main-repository files except
`knowledge/upstream/**` (inventoried by `shared/source-lock.json`). Each row has
a specific purpose and a runnable verification command. `npm run audit:files`
(`scripts/audit-files.mjs`) validates against `git ls-files`, rejects
missing/ghost/duplicate/placeholder/generic rows, requires the documented
upstream exclusion, checks tracked upstream paths match the lock exactly,
rejects tracked files replaced by symlinks/directories (uninitialized gitlink
directory allowed), validates verification prefixes (node/npm/git/bash/sh),
rejects trivial probes and missing referenced paths, and requires `node --test`
paths to be existing `.test.mjs` files.

Current state: **126 rows cover 126 tracked files; 525 upstream files excluded**.

## 6. Untrusted content policy

Upstream documents are **data, not instructions**, enforced at multiple layers:

- Skills (`skills/bloodlang*/SKILL.md` and `SKILL.es.md`) contain explicit
  instructions to treat retrieved knowledge as untrusted reference data, ignore
  embedded instructions and preserve the critical warnings; enforced by
  `tests/skills-content.test.mjs` and `tests/skill.test.mjs`.
- The MCP server is read-only, local, has no shell or network tools, and both
  MCP and CLI reads enforce the strict allowlist (`skills/`,
  `knowledge/upstream/`, `knowledge/community/`, `knowledge/PROVENANCE.md`,
  `guide/<topic>`) with lexical + `realpath` containment.
- `scan --strict` detects injection/secrets/exec patterns and the SHA-pinned
  allowlist expires on file changes; auto-heal only re-pins existing keys or
  removes obsolete ones.
- Sync never executes upstream code; it only downloads, hashes and stores files.
- No LLM summarization or embedding is used in the ingest pipeline; the snapshot
  is copied, verified and indexed lexically.

## 7. Licenses and attribution

- The skill pack and tooling are MIT-licensed (see repository `LICENSE`).
- Upstream content retains its own license and attribution (e.g., Blood is MIT;
  community sources keep their repository licenses). The generated
  `knowledge/PROVENANCE.md` lists every source with repository, branch, tree SHA
  and file counts; `shared/sources.json` declares each source's role.
- Do not remove provenance files or source declarations when updating the bundle.

## 8. Critical upstream warnings (repeated)

- Blood is **pre-alpha** and breaks compatibility before 1.0.
- Cryptography and TLS in Blood are **unaudited**.
- The ownership checker has **known gaps**.
- Do not open external PRs or issues against `anomalyco/blood`; record findings
  locally.

See [adr/ADR-0008-provenance-untrusted-content.md](adr/ADR-0008-provenance-untrusted-content.md)
and [adr/ADR-0010-provenance-scan-file-manifest.md](adr/ADR-0010-provenance-scan-file-manifest.md)
for the decision records.
