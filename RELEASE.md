# Release

Versioning, branch promotion, CI required checks, release engineering and
rollback for Blood Super Skills. Current version: **`0.2.1`** (`CHANGELOG.md`
section `## [0.2.1] - 2027-01-02`), prepared in the repository and **pending**
promotion by the repository operator/orchestrator. The previous release
**`v0.2.0`** is already published on GitHub (tag/release on `0e76912`, release
run `53226615584`); see "Current release state" below.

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
(via `sync-main-to-develop.yml` only if fast-forward is unavailable).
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

Published `v0.2.0` evidence: tag/release on `0e76912` (PR #28 squash), release
run `53226615584` success, assets tarball 4,482,727 B, `SHA256SUMS` 196 B and
SBOM 104,752 B.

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
site https://enerbydev.github.io/blood-Super-Skills/ returns HTTP 200 and the
`v0.2.0` docs run `53226579848` succeeded.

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
  Live Dependabot re-evaluation is pending once `v0.2.1` reaches `main`.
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
- [x] Docs public/internal synchronized to 0.2.1 reality with 100% manifests.
- [x] `v0.2.0` remote release evidence recorded (tag `0e76912`, run `53226615584`, assets, Pages HTTP 200, branch protection 9 checks, back-merge PR #29 `c80cb08`, aggregator `7b2a758` on `develop` pre-policy).
- [ ] Independent evaluation of the release preparation reviewed and approved (pending until the release PR is evaluated and merged).
- [ ] Operator/orchestrator: merge docs PRs, pin merged gitlinks, create `staging`, verify `release-candidate` artifact, merge release PR `staging → main` with a merge commit, tag `v0.2.1`, run `release.yml`, verify assets/SBOM, align `develop` to `main` (fast-forward, back-merge only if unavailable), delete `staging`.
- [ ] Operator/orchestrator: update aggregator submodule `blood-Super-Skills` on branch `main` pinned to the `v0.2.1` release commit, and verify Dependabot recursive-clone behavior on `main`.
- [ ] Operator (optional, not a blocker): provide npm OTP or a granular token with 2FA bypass and run `publish-npm` with `dry_run=false`.

## 9. Current release state (honest, 2027-01-02)

- Repository version: `0.2.1` (prepared); `CHANGELOG.md` contains `## [0.2.1] - 2027-01-02`;
  `check-version.mjs --tag v0.2.1` passes.
- **Released remotely:** `v0.2.0` tag/release on `0e76912` (release run `53226615584`),
  assets `blood-super-skills-0.2.0.tgz` (4,482,727 B), `SHA256SUMS` (196 B),
  `blood-super-skills-0.2.0.sbom.json` (104,752 B); Pages HTTP 200 (docs run
  `53226579848`); branch protection applied on `main` and `develop` with 9
  required checks, PR required, force-push/delete disabled, `enforce_admins`
  false; back-merge PR #29 `c80cb08`; aggregator `MySuperSkills` commit
  `7b2a758` (renamed submodule to `blood-Super-Skills`, branch `develop`,
  pre-policy — `v0.2.1` pins branch `main` to the release commit).
- **Pending for `v0.2.1` (operator/orchestrator):** final evaluation/approval of
  the release PR, docs PR merges and gitlink pins, `staging` branch creation,
  release PR merge to `main` with merge commit, tag `v0.2.1`, GitHub Release
  publication, `develop` alignment fast-forward, `staging` deletion, aggregator
  update on `main`, and Dependabot live re-evaluation on `main`. No remote
  action for `v0.2.1` is claimed by this repository state.
- **Not available:** real npm publication (publish run `53236039159` failed with
  EOTP/2FA; package 404; operator must supply OTP or granular token).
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
