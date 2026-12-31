# Release

Versioning, branch promotion, release engineering and rollback for Blood Super
Skills. Current version: `0.1.0`. Next release target: `v0.2.0` (**not released
yet**; `0.1.0` remains the version until the final release issue bumps it).

## 1. Versioning

The skill pack follows SemVer across all version carriers, which must always
match:

1. `VERSION`
2. `package.json#version`
3. `.claude-plugin/plugin.json#version`
4. `knowledge/manifest.json#bundleVersion`

- **MAJOR:** breaking change to MCP tool names/arguments, CLI commands or skill names.
- **MINOR:** new sources, skills, tools, or a Blood minor/feature bump with new docs.
- **PATCH:** refreshed snapshot, fixes to skills/scripts/index.

The upstream Blood pin (`knowledge/manifest.json.bloodLatest`, currently
`v0.0.28`, `generatedAt` `2026-12-31T14:43:59.902Z`) is tracked separately from
the skill version. See [reference/SKILL-VERSIONING.md](reference/SKILL-VERSIONING.md)
and [PROVENANCE.md](PROVENANCE.md).

`CHANGELOG.md` follows Keep a Changelog with an `[Unreleased]` section. A
governance test currently checks version consistency and changelog format; an
automated version check script and release workflow are planned.

## 2. Branch model and promotion

The repository uses `issue/*` branches, `develop` as integration branch,
`staging` as a temporary release-candidate branch created on demand from
`develop`, and `main` as the release branch. Squash merges are used for
feature/issue PRs. `main` only accepts `develop`, `staging` or `hotfix/*`;
`staging` never receives feature commits. See
[adr/ADR-0006-branch-model.md](adr/ADR-0006-branch-model.md) and
[guides/PUBLISHING.md](guides/PUBLISHING.md).

Promotion flow:

1. All issues for the release are merged into `develop` and CI is green.
2. Create temporary `staging` from `develop`.
3. Run the full release-candidate gate on `staging` (tests, validate,
   `eval --check`, `index --check`, verify, scan strict, audit files, docs audit,
   version check, `npm pack` + checksum) and attach the `release-candidate`
   artifact. *This workflow is planned; it does not exist in `0.1.0`.*
4. Fix failures through an issue branch PR to `develop`, then recreate
   `staging` from the updated `develop`.
5. For `v0.2.0`: bump the four version carriers, update `CHANGELOG.md` with
   `## [0.2.0] - 2026-12-31`, merge the release PR into `main`, tag `v0.2.0`,
   and run the release workflow.
6. Back-merge `main` into `develop` after release and delete the temporary
   `staging` branch.
7. Update the `enerBydev/MySuperSkills` aggregator submodule at path
   `blood-Super-Skills` (tracking branch `develop`) to the release commit merged
   and back-merged into `develop`, then commit the new gitlink.

Branch protection, PR policy checks and the staging/release workflows are
planned for `v0.2.0`; they are not active in `0.1.0`.

## 3. Release workflow (target state vs current)

| Step | Target state (v0.2.0) | Current state (0.1.0) |
| --- | --- | --- |
| Version consistency | `scripts/check-version.mjs` checks `VERSION`, `package.json`, `.claude-plugin/plugin.json` and changelog section. | Governance test checks version equality across the four carriers and Keep a Changelog format; no standalone script yet. |
| Release gate | Full test/coverage/validate/eval/index/verify/scan/audit/docs/package gate. | Only `node --test`, `validate`, `eval`, `index --check` run in CI on Node 22. |
| Packaging | `npm pack`, extraction smoke, `SHA256SUMS`, JSON SBOM. | `package.json` has `files`, `bin`, `engines`; no pack test or checksums yet. |
| GitHub Release | Tag-triggered workflow creates release and attaches tarball, checksums, SBOM. | No release workflow yet; releases are manual. |
| npm | Manual dispatch workflow, `dry_run` default true; real publish requires `NPM_TOKEN` and approval, not a `v0.2.0` blocker. | Not configured; not published. |
| Rollback | Revert sync/release commit, rebuild index, re-tag/patch release; docs gitlink pin reverted. | Manual git revert; index rebuild with `bloodlang index`. |

## 4. Docs submodules in a release

Documentation lives in two submodules: `docs/public` (HTTPS, public) and
`docs/internal` (SSH, private). For a release:

1. Merge documentation PRs in each docs repository first (public before internal
   if internal depends on public), updating each `FILE-MANIFEST.md` in its own repo.
2. In the main repository check out the exact merged commits inside each
   submodule and commit the updated gitlinks.
3. Run `npm run docs:audit` and the rest of the gates before tagging.
4. Never use `git submodule update --remote` in automation: the committed
   gitlink is the source of truth. See
   [adr/ADR-0005-docs-federation-submodules.md](adr/ADR-0005-docs-federation-submodules.md).

## 5. Release checklist (v0.2.0)

- [ ] All roadmap issues closed and evaluated; residual risks accepted and recorded.
- [ ] Full gate green locally and in CI matrix; branch protection evidence recorded.
- [ ] `VERSION`, `package.json`, `.claude-plugin/plugin.json`,
      `knowledge/manifest.json` all `0.2.0`; `CHANGELOG.md` has
      `## [0.2.0] - 2026-12-31` and no empty `[Unreleased]` on release.
- [ ] `npm pack` tarball excludes private docs, reports, coverage and temporary
      artifacts; smoke test runs the packed binary.
- [ ] `SHA256SUMS` and SBOM generated and attached to the GitHub Release.
- [ ] Docs public/internal synced to real command outputs and current status.
- [ ] `main` merged from `develop`/`staging`, tagged `v0.2.0`, back-merged to
      `develop`, `staging` deleted, aggregator submodule `blood-Super-Skills`
      (branch `develop`) updated to the merged release commit.

## 6. Current release state (honest)

- Version: `0.1.0` in repository; no `v0.2.0` tag or GitHub release exists.
- `v0.2.0` target is planned, not shipped. The project is pre-1.0; Blood itself
  is pre-alpha.
- Known compatibility: Blood `v0.0.28` snapshot; Blood pre-alpha warns that
  compatibility may break before 1.0.
- Security warnings remain in force for every release: crypto/TLS unaudited,
  ownership checker gaps, no external PRs to `anomalyco/blood`.
