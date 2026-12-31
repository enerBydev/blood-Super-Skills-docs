# Versioning, pins and update semantics

## Two versions

1. **Skill/bundle version** (`VERSION`, `package.json`, `.claude-plugin/plugin.json`,
   `knowledge/manifest.json.bundleVersion`): SemVer for the skill pack itself.
   - MAJOR: breaking change to MCP tool names/arguments, CLI commands or skill names.
   - MINOR: new sources, skills, tools, or a Blood minor/feature bump with new docs.
   - PATCH: refreshed snapshot, fixes to skills/scripts/index.
2. **Upstream Blood pin** (`knowledge/manifest.json.bloodLatest`, recorded in
   `shared/source-lock.json.generatedAt` and per-source tree SHAs): the exact
   `v0.0.x` release and `dev` tree SHAs the bundle was built from.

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

## Automated updates

`.github/workflows/blood-sync.yml` runs every 6 hours, on manual dispatch and on
`repository_dispatch` (`blood-release`). It:

1. runs `node tools/cli.mjs sync` (which also rebuilds the index),
2. runs the full test/eval/validate gate,
3. opens a PR `blood-sync/<tag>-<timestamp>` with the regenerated
   `knowledge/`, lock, manifest and index.

A human/agent reviews the PR (upstream is pre-alpha: read the release notes in
`knowledge/upstream/blood-core/releases/`), updates `CHANGELOG.md` when skill
behavior changed, and merges. Current `0.1.0` state: the workflow opens its PR
against the repository default branch (`main`), has no failure-issue handling
and does not run docs/provenance/scan gates yet; moving sync PRs to `develop`
and adding failure/staleness workflows are planned for `v0.2.0` (see
[RELEASE.md](../RELEASE.md)). Scheduled workflows run from the repository's
default branch after first publish.

## Rollback

Every sync is a commit/PR. To roll the knowledge back, revert the sync commit and
rebuild the index (`node tools/cli.mjs index`). Skills and code are independent of
the snapshot, so an older bundle works with newer CLI code within MAJOR.