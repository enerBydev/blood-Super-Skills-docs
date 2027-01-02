# Release

Versioning, branch promotion, CI required checks, release engineering and
rollback for Blood Super Skills. Current version: **`0.2.1`** (`CHANGELOG.md`
section `## [0.2.1] - 2027-01-02`), **released** on GitHub on 2027-01-02:
tag/release `v0.2.1` on merge commit `3c4bcec`, release run `53292697572`
success, published 2027-01-02T11:47:04Z with verified assets and
`main == develop == 3c4bcec`. The previous release **`v0.2.0`** (version date 2027-01-01; published
2027-01-02) is historical (tag/release on `0e76912`, release run `53226615584`);
see "Current release state" below. npm remains **not published** (EOTP/2FA blocker, package 404).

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
`v0.0.30`, `generatedAt` `2027-01-02T02:55:08.864Z`, 525 files / 4,864,726
bytes, 12 core releases, 44 advisories) is tracked separately from the skill
version. See [reference/SKILL-VERSIONING.md](reference/SKILL-VERSIONING.md)
and [PROVENANCE.md](PROVENANCE.md).

`CHANGELOG.md` follows Keep a Changelog. `scripts/check-version.mjs` enforces
carrier equality, `knowledge/manifest.json#bundleVersion` when present, a
well-formed non-empty section for the current version (`## [0.2.1] - 2027-01-02`,
`## [0.2.1]`, or bare heading; headings inside fenced code ignored), a non-empty
`## [Unreleased]` section when present, and `--tag vX.Y.Z` matching `VERSION`.
`extractReleaseNotes` (exported for `release.yml`) uses the same fence-aware
parser so fake headings inside fenced code are ignored.
Exit codes: 0 ok, 1 validation failure, 2 usage.

## 2. Branch model and promotion

The repository uses `issue/*` branches, `develop` as integration branch,
`staging` as a temporary release-candidate branch created on demand from
`develop`, and `main` as the release branch. Squash merges are used for
feature/issue PRs. `main` only accepts `develop`, `staging` or `hotfix/*`;
`staging` never receives feature PRs. The release PR `staging → main` is merged
with a **merge commit (not squash)** so `main` contains the full `develop`
history, and `develop` is then aligned to `main` by fast-forward (back-merge
via `sync-main-to-develop.yml` only if fast-forward is unavailable).
No force-push. See [adr/ADR-0006-branch-model.md](adr/ADR-0006-branch-model.md),
[adr/ADR-0011-ci-release-topology.md](adr/ADR-0011-ci-release-topology.md) and
[guides/PUBLISHING.md](guides/PUBLISHING.md).

PR policy (`pr-policy.yml` + `scripts/check-pr-policy.mjs`) validates:

- conventional commit title types (`feat, fix, docs, test, ci, chore, refactor, build, perf, revert`);
- issue reference `Closes/Fixes/Refs #N` in the PR body outside fenced,
  4-space/tab-indented code and HTML comments (backslash-escaped backticks are
  literal prose); bots `github-actions[bot]` and `dependabot[bot]` are exempt
  from the issue link but still subject to title/topology;
- topology: base `develop` accepts `issue-*`, `blood-sync/*`, `docs/*`,
  `dependabot/*`, `sync/*`; base `main` accepts only `develop`, `staging`,
  `hotfix/*`; base `staging` rejects PRs; other bases rejected;
- workflow tamper guard: PRs changing `.github/workflows/pr-policy.yml` require
  the `policy-change` label (maintainer reviewed); runs the policy script from
  the trusted base when present, with bootstrap fallback allowed only for
  same-repo PRs when the base lacks the script (fork PRs refused);
- `workflow_dispatch` with required `pr_number` input resolves the PR event via
  `gh api`, checks out the trusted base commit and fetches the PR head into a
  remote-tracking ref, so bot-created PRs (which do not trigger `pull_request`
  workflows when pushed with `GITHUB_TOKEN`) can still be evaluated;
- script main-module detection compares `realpath` on both sides, so symlinked
  invocations (macOS `/var` → `/private/var`, symlinked `TMPDIR`) run the gate
  instead of silently exiting 0.

Required checks for branch protection (exact check names produced by workflows):

| Check name | Workflow / condition |
| --- | --- |
| `verify (ubuntu-latest, node 20)` | `ci.yml` matrix |
| `verify (ubuntu-latest, node 22)` | `ci.yml` matrix |
| `verify (ubuntu-latest, node 24)` | `ci.yml` matrix |
| `verify (macos-latest, node 22)` | `ci.yml` matrix |
| `coverage` | `ci.yml` |
| `package` | `ci.yml` |
| `docs` | `ci.yml` |
| `bench` | `ci.yml` |
| `pr-policy` | `pr-policy.yml` |
| `release-candidate` | `staging.yml` (temporary staging branch gate) |
| `create-backmerge-pr` | `sync-main-to-develop.yml` (back-merge) |

Branch protection is **applied** on `main` and `develop` with the 9 required
checks above (`verify` Ubuntu Node 20/22/24, `verify` macOS Node 22,
`coverage`, `package`, `docs`, `bench`, `pr-policy`), pull request required,
force-push and deletion disabled, and `enforce_admins` false. `staging` is
created on demand from `develop`:
`git switch -c staging origin/develop && git push origin staging` and deleted
after promotion. No automated agent changes remote settings.

Promotion flow:

1. All issues for the release are merged into `develop` and CI is green.
2. Create temporary `staging` from `develop`.
3. `staging.yml` runs the release-candidate gate on `staging` (tests, validate,
   `eval --check --holdout`, `index --check`, verify, scan strict, audit files,
   docs audit public, version check when present, package smoke, `npm pack` +
   `SHA256SUMS`) and uploads the `release-candidate` artifact.
4. Fix failures through an issue branch PR to `develop`, then recreate
   `staging` from the updated `develop`.
5. Release PR to `main` from `staging` (or `develop` when the version bump and
   changelog section are already merged; `0.2.1` is the current version) merged
   with a **merge commit, not squash**.
6. Tag the release commit `vX.Y.Z` (human/orchestrator decision; the release
   workflow never creates tags) and push the tag; `release.yml` runs the full
   gate, builds artifacts, extracts release notes from `CHANGELOG.md` with the
   fence-aware parser and creates the GitHub Release with asset verification.
7. Align `develop` to `main` via fast-forward; if fast-forward is unavailable,
   `sync-main-to-develop.yml` opens a back-merge PR `main → develop` (or on
   dispatch) and it is merged.
8. Delete the temporary `staging` branch. Update the `enerBydev/MySuperSkills`
   aggregator submodule at path `blood-Super-Skills` — tracked branch
   `main`, pinned by gitlink to the **release commit** (not `develop`) — then
   commit the new gitlink.
9. Confirm GitHub Pages deploy (live at
   https://enerbydev.github.io/blood-Super-Skills/) and record operator
   evidence.

## 3. Release workflow (`release.yml`)

Triggered by tag push `v*` or manual dispatch with an existing tag; checks out
the tag detached; permissions `contents: write`; runs:

1. `node scripts/check-version.mjs --tag vX.Y.Z --json`;
2. full release gate: `npm test`, `validate`, `eval --check --holdout`,
   `index --check`, `verify`, `scan --strict`, `audit:files`,
   `docs:audit:public`, `npm run test:coverage`, `npm run package:smoke`
   (initializes only `docs/public`);
3. artifacts:
   - npm tarball `blood-super-skills-X.Y.Z.tgz` (excludes `docs/internal`,
     tests, evals, reports, `.git`, backups);
   - `SHA256SUMS` (LC_ALL=C sorted, tarball + SBOM checksums);
   - deterministic SBOM `blood-super-skills-X.Y.Z.sbom.json` (schema 1,
     `bomFormat: "blood-super-skills-sbom"`, package metadata, archive sha256/
     bytes, sorted per-file sha256/bytes);
4. release notes extracted from the `CHANGELOG.md` section for the tag using
   the exported fence-aware `extractReleaseNotes` (fake headings inside fenced
   code and malformed headings are ignored);
5. creates the GitHub Release (`gh release create ... --verify-tag`) or verifies
   an existing one, confirms required assets exist, downloads them back and
   compares sha256 against freshly generated artifacts, then runs
   `sha256sum -c SHA256SUMS`.

Published `v0.2.0` historical evidence (version date 2027-01-01; published
2027-01-02T01:03:17Z): tag/release on `0e76912` (PR #28 squash), release run
`53226615584` success, assets tarball 4,482,727 B, `SHA256SUMS` 196 B and
SBOM 104,752 B.

Published `v0.2.1` evidence: annotated tag `v0.2.1` (tag object
`73aee697aa283f2fb2a67a467423d43a4cbafe7a`) points to merge commit
`3c4bcec44f264e7cde86fe09b93ea992c8dd5314` of release PR #41; release workflow
run `53292697572` success; release published 2027-01-02T11:47:04Z at
https://github.com/enerBydev/blood-Super-Skills/releases/tag/v0.2.1. Assets:
`blood-super-skills-0.2.1.tgz` (4,805,458 B, SHA256
`f6e53f30123e7b1b7a8c2235290764dc2d6549943a50b1d67f9751eaccbd9e42`),
`SHA256SUMS` (196 B, SHA256
`5f07dae6da9b18304c45d8de393bd9d38392e0dc5525c39629b0a28063e174e8`) and
`blood-super-skills-0.2.1.sbom.json` (111,226 B, SHA256
`c97fb326da8b3a2054e485304fb8a99d9ace6dc2cf1ee6cde846229fcd0d15c7`); `sha256sum -c` OK. Staging
run `53292222963` succeeded and the `staging` branch was deleted afterwards.
Docs public PR #5 merge `8c919a3e7aa42df205b1dcedc801d343db942cbd` and docs
internal PR #5 merge `3fc8498e32c9be3324d4143d316dee62f72bee82` are pinned in
`3c4bcec`. PR #41 required label `policy-change` because promotion modified
`.github/workflows/pr-policy.yml` relative to old `main`; the label was created
and `pr-policy` passed. `develop` was aligned to `main` by fast-forward
(`main == develop == 3c4bcec`; `develop` push CI run `53292659155` success).
`sync-main-to-develop.yml` did not run on the release event because
`GITHUB_TOKEN`-created releases do not trigger workflows, but no back-merge was
needed as `main == develop`. Stale PR #37 was closed and its `blood-sync`
branch deleted.

## 4. npm policy

- `publish-npm.yml` is manual dispatch with `dry_run: true` by default. Dry-run
  needs no token and no OIDC: runs `check-version`, `npm pack --dry-run` and
  asserts required files present and forbidden paths absent.
- Real publish (`dry_run=false`) uses repository secret `NPM_TOKEN` (configured)
  and, within `publish-npm.yml`, only the `publish` job has `id-token: write`
  for `npm publish --provenance --access public` (Node 24); the `mode` and
  `dry-run` jobs stay read-only.
- **No npm package has been published.** Publish run `53236039159` failed with
  `EOTP` (2FA required) and `blood-super-skills` still returns 404 on npm; the
  operator must supply an OTP or a granular npm token with 2FA bypass before a
  real publish can succeed. Real npm publication is **not** a `v0.2.1` release
  requirement; the blocker is recorded and deferred.

## 5. GitHub Pages

`docs.yml` audits public docs and builds a Jekyll site from `docs/public` only
on pushes to `main` (and audits on PRs; never deploys from PRs or touches
`docs/internal`). GitHub Pages is enabled (Source = GitHub Actions); the public
site https://enerbydev.github.io/blood-Super-Skills/ returns HTTP 200. The
`v0.2.1` docs run `53292653580` succeeded (historical `v0.2.0` docs run
`53226579848`).

## 6. Scheduling and security workflows

- `blood-sync.yml`: every 6h (`:23`), dispatch and `blood-release`
  repository_dispatch; syncs (paginating core Blood `vX.Y.Z` releases only and
  auto-healing the scan allowlist via `tools/sync-heal.mjs`: re-pins existing
  entries, removes obsolete entries, never auto-allows new findings), runs the
  full gate (tests, validate, eval --check --holdout, index --check, verify,
  scan --strict, audit:files), opens a PR against `develop` with label
  `knowledge-sync` (or no PR if unchanged), maintains a `sync-failure` issue on
  failure. Permissions include `actions: write`; after creating the PR it
  captures the PR number, dispatches `ci.yml` on the sync branch and
  `pr-policy.yml` in `workflow_dispatch` mode with `pr_number`, and attempts
  `gh pr merge --auto --squash` best-effort (warnings, never failing PR
  creation, if dispatch or auto-merge is unavailable).
- `monitor.yml`: daily freshness monitor plus upstream Blood core release check
  (`gh api repos/anomalyco/blood/releases?per_page=100 --paginate --slurp` +
  `scripts/check-upstream-release.mjs`) feeding the `staleness` issue and
  `monitor-report` artifact (`monitor.json`, `upstream-release.json`).
- `benchmark.yml`: weekly benchmark measurement + `--check` with artifact.
- `codeql.yml`, `scorecard.yml`, `dependency-review.yml` + Dependabot config:
  CodeQL analysis, OpenSSF Scorecard and dependency review.
  `dependency-review.yml` runs on pull requests with read-only permissions and
  skips the review action with an explicit notice while `package.json` declares
  zero dependencies; it runs `fail-on-severity: high` as soon as dependencies
  are added.
- Dependabot root cause and fix: recursive clones (including Dependabot's
  shallow recursive clone) tried to fetch the private SSH `docs/internal`
  submodule, failed with 404/403 and left `docs/public` dirty. `.gitmodules`
  now declares `branch = main` for both docs submodules and `update = none` for
  `docs/internal`, so recursive clones skip the private repository and the
  superproject stays clean; `docs/README.md` documents the explicit override
  `git -c submodule.docs/internal.update=checkout submodule update --init docs/internal`.
  Dependabot was re-evaluated live on `main` commit `3c4bcec`: the
  `github_actions` dynamic run `53292658331` succeeded (previous failure
  `53226587413`) and opened PR #42 "ci(actions)(deps): bump the github-actions
  group with 3 updates" (updates `.github/workflows/docs.yml`, 3 additions /
  3 deletions); the `npm_and_yarn` dynamic run `53292658412` also succeeded.
- Permissions follow least privilege at workflow and job scope: read-only
  top-level permissions for `ci`, `pr-policy`, `staging`, `benchmark`, `docs`,
  `codeql`, `scorecard`, `dependency-review` and `publish-npm`; write scopes only
  where required (`blood-sync`: contents/pull-requests/issues/actions; `monitor`:
  issues; `release`: contents; `sync-main-to-develop`: contents/pull-requests;
  `docs` deploy job: pages + id-token; `codeql` analyze job:
  security-events; `scorecard` analysis job: security-events + id-token;
  `publish-npm` publish job: id-token only, with dry-run/mode jobs read-only).
- All GitHub Actions references are pinned to full 40-hex commit SHAs.

## 7. Docs submodules in a release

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

## 8. Release checklist (v0.2.1)

- [x] v0.2.1 implementation complete: Blood `v0.0.30` snapshot sync, self-healing allowlist, upstream release monitor, routing `context_gate`, security and docs-audit hardening, release-notes fence-aware extraction, branch/release policy and evidence in docs.
- [x] Full gate green locally (402 tests with both docs submodules; 389+13 without; 395+7 public-only; coverage thresholds 90/80/92; eval --check --holdout 209/209; verify 525/525; scan --strict 526/7/0/0; audit:files 126/126; docs audit; package smoke; check-version --tag v0.2.1).
- [x] `VERSION`, `package.json`, `.claude-plugin/plugin.json`, `knowledge/manifest.json` all `0.2.1`; `CHANGELOG.md` has `## [0.2.1] - 2027-01-02` and non-empty `[Unreleased]`.
- [x] Docs public/internal synchronized to 0.2.1 reality with 100% manifests; docs public PR #5 merge `8c919a3` and internal PR #5 merge `3fc8498` pinned.
- [x] `v0.2.0` historical release (version date 2027-01-01; published 2027-01-02) evidence recorded (tag `0e76912`, run `53226615584`, assets, Pages HTTP 200, branch protection 9 checks, back-merge PR #29 `c80cb08`, aggregator `7b2a758` on `develop` pre-policy).
- [x] Independent evaluation/release review completed and release PR #41 merged with merge commit `3c4bcec` (label `policy-change` applied for the workflow modification; `pr-policy` passed).
- [x] Operator/orchestrator: docs PRs merged and gitlinks pinned; `staging` created and `release-candidate` verified (run `53292222963` success); release PR merged to `main` with merge commit `3c4bcec`; tag `v0.2.1` pushed; `release.yml` run `53292697572` success; assets/SBOM verified (`sha256sum -c` OK); `develop` aligned to `main` by fast-forward (`main == develop == 3c4bcec`, CI run `53292659155` success); `staging` deleted.
- [x] Operator/orchestrator: aggregator submodule `blood-Super-Skills` updated on branch `main` at commit `eb11cd5` pinned to `3c4bcec`; Dependabot recursive-clone behavior verified live on `main` (run `53292658331` success, PR #42 opened; `npm_and_yarn` run `53292658412` success).
- [ ] Operator (optional, not a blocker): provide npm OTP or a granular token with 2FA bypass and run `publish-npm` with `dry_run=false`; the npm package is still unpublished (404).

## 9. Current release state (honest, 2027-01-02)

- Repository version: `0.2.1` (released); `CHANGELOG.md` contains `## [0.2.1] - 2027-01-02`;
  `check-version.mjs --tag v0.2.1` passes.
- **Released remotely:** `v0.2.1` tag/release on merge commit `3c4bcec`
  (annotated tag object `73aee697aa283f2fb2a67a467423d43a4cbafe7a`), release run
  `53292697572` success, published 2027-01-02T11:47:04Z at
  https://github.com/enerBydev/blood-Super-Skills/releases/tag/v0.2.1; assets
  `blood-super-skills-0.2.1.tgz` (4,805,458 B, SHA256
  `f6e53f30123e7b1b7a8c2235290764dc2d6549943a50b1d67f9751eaccbd9e42`),
  `SHA256SUMS` (196 B, SHA256
  `5f07dae6da9b18304c45d8de393bd9d38392e0dc5525c39629b0a28063e174e8`) and
  `blood-super-skills-0.2.1.sbom.json` (111,226 B, SHA256
  `c97fb326da8b3a2054e485304fb8a99d9ace6dc2cf1ee6cde846229fcd0d15c7`), verified with `sha256sum -c` OK. `main == develop == 3c4bcec` (fast-forward alignment;
  `develop` push CI run `53292659155` success); staging run `53292222963`
  success and the `staging` branch deleted; docs public PR #5 merge `8c919a3`
  and internal PR #5 merge `3fc8498` pinned; Pages HTTP 200 (docs run
  `53292653580`); branch protection applied on `main` and `develop` with 9
  required checks, PR required, force-push/delete disabled, `enforce_admins`
  false. PR #41 was merged with a merge commit (not squash) and required label
  `policy-change` because promotion modified `.github/workflows/pr-policy.yml`
  relative to old `main`; `pr-policy` passed. `sync-main-to-develop.yml` did
  not run on the release event because `GITHUB_TOKEN`-created releases do not
  trigger workflows, but no back-merge was needed since `main == develop`.
  Stale PR #37 was closed and its `blood-sync` branch deleted. Aggregator
  `enerBydev/MySuperSkills` commit `eb11cd5` tracks branch `main` pinned to the
  release commit `3c4bcec` (submodule path `blood-Super-Skills`; previous
  `7b2a758` was pre-policy on `develop`). Dependabot was verified live on
  `main` commit `3c4bcec`: `github_actions` run `53292658331` success and PR #42
  opened (updates `.github/workflows/docs.yml`, 3 additions / 3 deletions);
  `npm_and_yarn` run `53292658412` success; `.gitmodules` keeps `update = none`
  on `docs/internal`.
- **Historical release (version date 2027-01-01; published 2027-01-02):**
  `v0.2.0` tag/release on `0e76912` (release run `53226615584`), assets `blood-super-skills-0.2.0.tgz` (4,482,727 B),
  `SHA256SUMS` (196 B), `blood-super-skills-0.2.0.sbom.json` (104,752 B); Pages
  HTTP 200 (docs run `53226579848`); back-merge PR #29 `c80cb08`.
- **Not available / pending operator action:** no npm package has been
  published: publish run `53236039159` failed with EOTP/2FA required and
  `blood-super-skills` returns 404 on npm; the operator must supply an OTP or a
  granular token with 2FA bypass. This pending action is not a `v0.2.1`
  blocker.
- Known limitations: Blood is pre-alpha (snapshot `v0.0.30`); crypto/TLS
  unaudited; ownership checker gaps; no upstream PRs to `anomalyco/blood`;
  `blood-sync` CI dispatch and auto-merge are best-effort; semantic QA
  expectations can drift with upstream prose changes and may require curation;
  residual low-severity limits (sanitizer over-redaction, contextual NFD/split-
  token Unicode heuristics, conservative TOML subset in Codex registration,
  coverage variance around baseline, generic routing ambiguity, Cursor rule
  only in project scope) are documented and reviewed by maintainers.

## 10. Rollback

Every sync or release is a commit/PR. To roll back knowledge, revert the sync
commit, rebuild the index (`node tools/cli.mjs index`), and run `validate`,
`verify`, `scan --strict`, `audit:files` and `eval --check --holdout`. If an
allowlist entry became stale after rollback, update it to the restored file's
SHA or revert the accompanying allowlist commit. A release rollback reverts the
release PR/commits on `main`, publishes a patch tag (for example `v0.2.2`), and
updates the aggregator gitlink on `main` after alignment.
