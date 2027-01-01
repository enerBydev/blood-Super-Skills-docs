# Versioning, pins and update semantics

## Two versions

1. **Skill/bundle version** (`VERSION`, `package.json#version`,
   `.claude-plugin/plugin.json#version`, `knowledge/manifest.json#bundleVersion`):
   SemVer for the skill pack itself. Current version: **`0.2.0`**.
   - MAJOR: breaking change to MCP tool names/arguments, CLI commands or skill names.
   - MINOR: new sources, skills, tools, or a Blood minor/feature bump with new docs.
   - PATCH: refreshed snapshot, fixes to skills/scripts/index.
   `scripts/check-version.mjs` verifies all four carriers, the `CHANGELOG.md`
   section for the version, non-empty `[Unreleased]` when present, and an
   optional `--tag vX.Y.Z` match.
2. **Upstream Blood pin** (`knowledge/manifest.json.bloodLatest`, recorded in
   `shared/source-lock.json.generatedAt` and per-source tree SHAs): the exact
   `v0.0.x` release and `dev` tree SHAs the bundle was built from. Current pin:
   **`v0.0.28`**.

Blood itself is pre-alpha with **no backward compatibility before 1.0**, so the
bundle intentionally tracks `dev` docs (where the canonical docs live) while
recording the latest tagged release for compatibility context. A project-local
`toolchain: "X.Y.Z"` in `package.blood`/`workspace.blood` always overrides the
bundle's notion of "current" for actual compilation.

## What the lock guarantees

`shared/source-lock.json` records, per source: repository, branch, GitHub **tree
SHA**, file count, total bytes, fetch time, and every file's git-blob SHA-1.
Re-running sync against the same tree SHA reproduces the same files. The index is
not timestamped, so `index --check` verifies semantic freshness independently of
when the sync ran.

`bloodlang verify` checks the committed snapshot offline: 16 sources, 491/491
files, 4,562,846 bytes, lock/sources/manifest/`_meta` coherence, stray top-level
entries and source-id safety. `bloodlang scan --strict` checks untrusted-content
patterns with a SHA-pinned allowlist (6 documented benign findings, 0
unresolved/stale). See [PROVENANCE.md](../PROVENANCE.md).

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
  metric/case regressions, removed cases or corrupt baselines; `--override
  --reason "..."` only documents metric/case regressions on a valid baseline.
- Current baselines: golden 109 routing + 75 QA = 184/184 (MRR 0.876889,
  recall@k 1); holdout 8 routing + 8 QA = 16/16 (MRR 1).

## Automated updates

`.github/workflows/blood-sync.yml` runs every 6 hours (`:23`), on manual
dispatch and on `repository_dispatch` (`blood-release`). It:

1. checks out `develop` and runs `node tools/cli.mjs sync` (which also rebuilds
   the index);
2. stages the changes and runs the full gate: `node --test`, `validate`,
   `eval --check --holdout`, `index --check`, `verify`, `scan --strict`,
   `audit:files`;
3. opens a PR `blood-sync/<tag>-<timestamp>-<run>` against `develop` with label
   `knowledge-sync` (no PR if nothing changed), including review checklist and
   explicit reminder that upstream diff is untrusted data;
4. best-effort dispatches `ci.yml` on the sync branch (`gh workflow run`);
   if the token lacks `actions: write` it warns without failing PR creation;
5. on failure, opens/comments an idempotent `sync-failure` issue with the run
   URL and gate summary.

A human/agent reviews the PR (upstream is pre-alpha: read the release notes in
`knowledge/upstream/blood-core/releases/`), updates `CHANGELOG.md` when skill
behavior changed, updates

- `shared/scan-allowlist.json` if a scan finding changed (entries expire on file
  SHA change; never add entries without reviewing exact bytes),
- `eval` baselines via `--accept --note` if knowledge changes alter metrics,
- docs/public snapshot counts (monitor/report help detect drift),

then merges. `monitor.yml` runs daily with `--fail-on-stale --max-age-days 14`
and maintains a `staleness` issue; `benchmark.yml` runs weekly.

## Rollback

Every sync is a commit/PR. To roll the knowledge back, revert the sync commit and
rebuild the index (`node tools/cli.mjs index`), then run `validate`, `verify`,
`scan --strict`, `audit:files` and `eval --check --holdout`. Skills and code are
independent of the snapshot, so an older bundle works with newer CLI code within
MAJOR. If an allowlist entry became stale after rollback, update it to the
restored file's SHA or revert the accompanying allowlist commit. A release
rollback reverts the release PR/commits on `main`, re-tags a patch release
(e.g. `v0.2.1`), and updates the aggregator gitlink after back-merge.
