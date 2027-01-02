# Versioning, pins and update semantics

## Two versions

1. **Skill/bundle version** (`VERSION`, `package.json#version`,
   `.claude-plugin/plugin.json#version`, `knowledge/manifest.json#bundleVersion`):
   SemVer for the skill pack itself. Current version: **`0.2.1`** (released
   2027-01-02: tag/release `v0.2.1` on `3c4bcec`, run `53292697572`; `v0.2.0`
   historical).
   - MAJOR: breaking change to MCP tool names/arguments, CLI commands or skill names.
   - MINOR: new sources, skills, tools, or a Blood minor/feature bump with new docs.
   - PATCH: refreshed snapshot, fixes to skills/scripts/index.
   `scripts/check-version.mjs` verifies all four carriers, the `CHANGELOG.md`
   section for the version (fence-aware), non-empty `[Unreleased]` when present,
   and an optional `--tag vX.Y.Z` match. `extractReleaseNotes` exports the same
   fence-aware parser for `release.yml`.
2. **Upstream Blood pin** (`knowledge/manifest.json.bloodLatest`, recorded in
   `shared/source-lock.json.generatedAt` and per-source tree SHAs): the exact
   `v0.0.x` release and `dev` tree SHAs the bundle was built from. Current pin:
   **`v0.0.30`** (`generatedAt` `2027-01-02T02:55:08.864Z`, 525 files,
   4,864,726 bytes, 12 core releases, 44 advisories).

Blood itself is pre-alpha with **no backward compatibility before 1.0**, so the
bundle intentionally tracks `dev` docs (where the canonical docs live) while
recording the latest tagged core release for compatibility context. The ingest
paginates GitHub releases (`releases?per_page=100`) and keeps only core
`vX.Y.Z` releases for `_meta/releases.json` and `bloodLatest`; satellite or
prerelease/draft tags are ignored. A project-local `toolchain: "X.Y.Z"` in
`package.blood`/`workspace.blood` always overrides the bundle's notion of
"current" for actual compilation.

## What the lock guarantees

`shared/source-lock.json` records, per source: repository, branch, GitHub **tree
SHA**, file count, total bytes, fetch time, and every file's git-blob SHA-1.
Re-running sync against the same tree SHA reproduces the same files. The index is
not timestamped, so `index --check` verifies semantic freshness independently of
when the sync ran.

`bloodlang verify` checks the committed snapshot offline: 16 sources, 525/525
files, 4,864,726 bytes, lock/sources/manifest/`_meta` coherence, stray top-level
entries, source-id safety and structured unreadable-file errors.
`bloodlang scan --strict` checks untrusted-content patterns with a SHA-pinned
allowlist (7 documented benign findings on 526 scanned files, 0
unresolved/stale). After sync, `tools/sync-heal.mjs` re-pins existing
`(path, rule)` entries whose file SHA changed and removes entries whose finding
disappeared; it never auto-allows new findings (those fail `scan --strict`
until a human reviews them). See [PROVENANCE.md](../PROVENANCE.md).

## Eval baseline schema

Eval baselines (`evals/baseline.json` and `evals/baseline-holdout.json`) use
**schema 2**:

- `kind: "bloodlang-eval-baseline"`, `set: "golden" | "holdout"`, optional
  `note`;
- aggregate `metrics` for `routing`, `golden` and `overall` (totals, passed,
  failed, pass rate; recall@k/MRR for QA sets);
- per-case entries with `key`, expectation fields and `ok`, plus per-case
  `recallAtK`/`reciprocalRank` for QA (and holdout routing/golden cases).
- No timestamps or volatile host data. Update only with
  `bloodlang eval --accept --note "..."` (requires all cases passing; add
  `--holdout` to also write `evals/baseline-holdout.json`). `--check` fails on
  metric/case regressions, removed cases or corrupt baselines (distinguishing
  `baseline-invalid` from `baseline-missing`); `--override --reason "..."` only
  documents metric/case regressions on a valid baseline.
- Current baselines: golden 118 routing + 75 QA = 193/193 (MRR 0.879333,
  recall@k 1); holdout 8 routing + 8 QA = 16/16 (MRR 1), 209 total with holdout.
- Known limitation: semantic QA expectations can drift when upstream prose
  changes and may require curation.

## Automated updates

`.github/workflows/blood-sync.yml` runs every 6 hours (`:23`), on manual
dispatch and on `repository_dispatch` (`blood-release`). It:

1. checks out `develop` and runs `node tools/cli.mjs sync` (which paginates
   core releases, rebuilds the index and runs `tools/sync-heal.mjs`);
2. stages the changes and runs the full gate: `node --test`, `validate`,
   `eval --check --holdout`, `index --check`, `verify`, `scan --strict`,
   `audit:files`;
3. opens a PR `blood-sync/<tag>-<timestamp>-<run>` against `develop` with label
   `knowledge-sync` (no PR if nothing changed), including review checklist and
   explicit reminder that upstream diff is untrusted data;
4. captures the PR number, dispatches `ci.yml` on the sync branch and
   `pr-policy.yml` in `workflow_dispatch` mode with `pr_number`, and attempts
   `gh pr merge --auto --squash` best-effort (warnings, never failing PR
   creation, if the token lacks `actions: write` or auto-merge is unavailable);
5. on failure, opens/comments an idempotent `sync-failure` issue with the run
   URL and gate summary.

A human/agent reviews the PR (upstream is pre-alpha: read the release notes in
`knowledge/upstream/blood-core/releases/`), updates `CHANGELOG.md` when skill
behavior changed, updates

- `shared/scan-allowlist.json` only after reviewing why a new finding exists
  (auto-heal already re-pins existing entries/removes obsolete ones; entries
  expire on file SHA change; never add entries without reviewing exact bytes),
- `eval` baselines via `--accept --note` if knowledge changes alter metrics
  (semantic QA drift may require curation),
- docs/public snapshot counts (monitor/report help detect drift),

then merges. `monitor.yml` runs daily with `--fail-on-stale --max-age-days 14`
and compares the latest core Blood release with `manifest.bloodLatest` via
`scripts/check-upstream-release.mjs`; it maintains a `staleness` issue and
uploads `monitor-report` (`monitor.json`, `upstream-release.json`).
`benchmark.yml` runs weekly.

## Rollback

Every sync is a commit/PR. To roll the knowledge back, revert the sync commit and
rebuild the index (`node tools/cli.mjs index`), then run `validate`, `verify`,
`scan --strict`, `audit:files` and `eval --check --holdout`. Skills and code are
independent of the snapshot, so an older bundle works with newer CLI code within
MAJOR. If an allowlist entry became stale after rollback, update it to the
restored file's SHA or revert the accompanying allowlist commit. A release
rollback reverts the release PR/commits on `main`, re-tags a patch release
(for example `v0.2.2`), and updates the aggregator gitlink on `main` after
alignment.
