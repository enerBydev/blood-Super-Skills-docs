# Release

Versioning, branch promotion, CI required checks, release engineering and
rollback for Blood Super Skills. Current version: **`0.2.0`** (`CHANGELOG.md`
section `## [0.2.0] - 2027-01-01`). The GitHub tag/release `v0.2.0` is created
by the orchestrator after promotion; see "Current release state" below.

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

`CHANGELOG.md` follows Keep a Changelog. `scripts/check-version.mjs` enforces
carrier equality, `knowledge/manifest.json#bundleVersion` when present, a
well-formed non-empty section for the current version (`## [0.2.0] - 2027-01-01`,
`## [0.2.0]`, or bare heading; headings inside fenced code ignored), a non-empty
`## [Unreleased]` section when present, and `--tag vX.Y.Z` matching `VERSION`.
Exit codes: 0 ok, 1 validation failure, 2 usage.

## 2. Branch model and promotion

The repository uses `issue/*` branches, `develop` as integration branch,
`staging` as a temporary release-candidate branch created on demand from
`develop`, and `main` as the release branch. Squash merges are used for
feature/issue PRs. `main` only accepts `develop`, `staging` or `hotfix/*`;
`staging` never receives feature PRs. See
[adr/ADR-0006-branch-model.md](adr/ADR-0006-branch-model.md),
[adr/ADR-0011-ci-release-topology.md](adr/ADR-0011-ci-release-topology.md) and
[guides/PUBLISHING.md](guides/PUBLISHING.md).

PR policy (`pr-policy.yml` + `scripts/check-pr-policy.mjs`) validates:

- conventional commit title types (`feat, fix, docs, test, ci, chore, refactor, build, perf, revert`);
- issue reference `Closes/Fixes/Refs #N` in the PR body outside code (bots
  `github-actions[bot]` and `dependabot[bot]` are exempt from the issue link but
  still subject to title/topology);
- topology: base `develop` accepts `issue-*`, `blood-sync/*`, `docs/*`,
  `dependabot/*`, `sync/*`; base `main` accepts only `develop`, `staging`,
  `hotfix/*`; base `staging` rejects PRs; other bases rejected;
- workflow tamper guard: PRs changing `.github/workflows/pr-policy.yml` require
  the `policy-change` label (maintainer reviewed); runs the policy script from
  the trusted base when present, with bootstrap fallback allowed only for
  same-repo PRs when the base lacks the script (fork PRs refused).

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

Branch protection/rules on `main` and `develop` (require PR, no force-push,
no deletion, required checks above) are applied by the operator/orchestrator and
recorded as release evidence by the repository operator; no automated agent
changes remote settings. `staging` is created on demand from `develop`:
`git switch -c staging origin/develop && git push origin staging` and deleted
after promotion.

Promotion flow:

1. All issues for the release are merged into `develop` and CI is green.
2. Create temporary `staging` from `develop`.
3. `staging.yml` runs the release-candidate gate on `staging` (tests, validate,
   `eval --check --holdout`, `index --check`, verify, scan strict, audit files,
   docs audit public, version check when present, package smoke, `npm pack` +
   `SHA256SUMS`) and uploads the `release-candidate` artifact.
4. Fix failures through an issue branch PR to `develop`, then recreate
   `staging` from the updated `develop`.
5. Release PR to `main` from `staging`/`develop` with the version bump and
   changelog section already merged (0.2.0 is the current version); squash merge.
6. Tag the release commit `v0.2.0` (human/orchestrator decision; the release
   workflow never creates tags) and push the tag; `release.yml` runs the full
   gate, builds artifacts, extracts release notes from `CHANGELOG.md` and creates
   the GitHub Release with asset verification.
7. `sync-main-to-develop.yml` opens the back-merge PR `main → develop` (or on
   dispatch); merge it.
8. Delete the temporary `staging` branch. Update the `enerBydev/MySuperSkills`
   aggregator submodule at path `blood-Super-Skills` (branch `develop`) to the
   release commit merged and back-merged into `develop`, then commit the new
   gitlink.

## 3. Release workflow (`release.yml`)

Triggered by tag push `v*` or manual dispatch with an existing tag; checks out
the tag detached; permissions `contents: write`; runs:

1. `node scripts/check-version.mjs --tag vX.Y.Z --json`;
2. full release gate: `npm test`, `validate`, `eval --check --holdout`,
   `index --check`, `verify`, `scan --strict`, `audit:files`,
   `docs:audit:public`, `npm run test:coverage`, `npm run package:smoke`
   (initializes only `docs/public`);
3. artifacts:
   - npm tarball `blood-super-skills-0.2.0.tgz` (567 files, ~4.48 MB; excludes
     `docs/internal`, tests, evals, reports, `.git`, backups);
   - `SHA256SUMS` (LC_ALL=C sorted, tarball + SBOM checksums);
   - deterministic SBOM `blood-super-skills-0.2.0.sbom.json` (schema 1,
     `bomFormat: "blood-super-skills-sbom"`, package metadata, archive sha256/
     bytes, sorted per-file sha256/bytes);
4. release notes extracted from the `CHANGELOG.md` section for the tag
   (current documented limitation: extraction is not fence-aware, so headings
   inside fenced code blocks in the release section would be treated as section
   boundaries);
5. creates the GitHub Release (`gh release create ... --verify-tag`) or verifies
   an existing one, confirms required assets exist, downloads them back and
   compares sha256 against freshly generated artifacts, then runs
   `sha256sum -c SHA256SUMS`.

## 4. npm policy

- `publish-npm.yml` is manual dispatch with `dry_run: true` by default. Dry-run
  needs no token and no OIDC: runs `check-version`, `npm pack --dry-run` and
  asserts required files present and forbidden paths absent.
- Real publish (`dry_run=false`) requires repository secret `NPM_TOKEN`;
  without it the job fails clearly. Within `publish-npm.yml`, only the
  `publish` job has `id-token: write` for `npm publish --provenance --access public`
  (Node 24); the `mode` and `dry-run` jobs stay read-only.
- **`NPM_TOKEN` is not configured; no npm package has been published.** Real npm
  publication is **not** a `v0.2.0` release requirement.

## 5. GitHub Pages

`docs.yml` audits public docs and builds a Jekyll site from `docs/public` only
on pushes to `main` (and audits on PRs; never deploys from PRs or touches
`docs/internal`). Deployment requires the repository operator to enable GitHub
Pages with Source = GitHub Actions in repository settings; **Pages is not yet
enabled** as part of this repository's preparation and must be enabled before
expecting a deployed site.

## 6. Scheduling and security workflows

- `blood-sync.yml`: every 6h (`:23`), dispatch and `blood-release`
  repository_dispatch; syncs, runs full gate (tests, validate, eval --check
  --holdout, index --check, verify, scan --strict, audit:files), opens a PR
  against `develop` with label `knowledge-sync` (or no PR if unchanged),
  maintains a `sync-failure` issue on failure. It attempts
  `gh workflow run ci.yml` on the sync branch best-effort; if the token lacks
  `actions: write` it warns and the PR can be validated via dispatch/re-run.
- `monitor.yml`: daily freshness monitor with `staleness` issue and artifact.
- `benchmark.yml`: weekly benchmark measurement + `--check` with artifact.
- `codeql.yml`, `scorecard.yml`, `dependency-review.yml` + Dependabot config:
  CodeQL analysis, OpenSSF Scorecard and dependency review.
  `dependency-review.yml` runs on pull requests with read-only permissions and
  skips the review action with an explicit notice while `package.json` declares
  zero dependencies; it runs `fail-on-severity: high` as soon as dependencies
  are added.
- Permissions follow least privilege at workflow and job scope: read-only
  top-level permissions for `ci`, `pr-policy`, `staging`, `benchmark`, `docs`,
  `codeql`, `scorecard`, `dependency-review` and `publish-npm`; write scopes only
  where required (`blood-sync`: contents/pull-requests/issues; `monitor`: issues;
  `release`: contents; `sync-main-to-develop`: contents/pull-requests; `docs`
  deploy job: pages + id-token; `codeql` analyze job: security-events;
  `scorecard` analysis job: security-events + id-token; `publish-npm` publish
  job: id-token only, with dry-run/mode jobs read-only).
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

## 8. Release checklist (v0.2.0)

- [x] v0.2.0 implementation complete (issues #3–#11 merged and documented; issue #12 release preparation synchronized); accepted limitations recorded.
- [ ] Final evaluation of the release preparation reviewed and approved (pending until the release PR is evaluated and merged).
- [x] Full gate green locally (367 tests, coverage thresholds, eval --check
      --holdout, verify, scan --strict, audit:files, docs audit, package smoke,
      check-version --tag v0.2.0); CI matrix/workflows configured.
- [x] `VERSION`, `package.json`, `.claude-plugin/plugin.json`,
      `knowledge/manifest.json` all `0.2.0`; `CHANGELOG.md` has
      `## [0.2.0] - 2027-01-01` and non-empty `[Unreleased]`.
- [x] Docs public/internal synchronized to 0.2.0 reality with 100% manifests.
- [x] `npm pack` tarball excludes private docs/tests/evals/backups/author paths;
      package smoke runs the packed CLI and MCP.
- [ ] Operator/orchestrator: complete final evaluation/approval of the release PR, merge docs PRs, pin merged gitlinks, create `staging`, verify `release-candidate` artifact, merge release PR to `main`, tag `v0.2.0`, run `release.yml`, verify assets/SBOM, back-merge `main→develop`, delete `staging`.
- [ ] Operator/orchestrator: enable GitHub Pages, apply branch protection with
      the required checks above and record evidence, update aggregator submodule
      `blood-Super-Skills` (branch `develop`) to the release commit.
- [ ] Operator (optional, not a blocker): configure `NPM_TOKEN` and run
      `publish-npm` with `dry_run=false` if npm publication is desired.

## 9. Current release state (honest, 2027-01-01)

- Repository version: `0.2.0`; `CHANGELOG.md` contains `## [0.2.0] - 2027-01-01`;
  `check-version.mjs --tag v0.2.0` passes.
- **Not yet performed by this preparation:** final evaluation/approval of the release PR, `staging` branch creation, release PR merge to `main`, tag `v0.2.0`, GitHub Release publication, Pages enablement, branch protection application, aggregator gitlink update.
- **Not available:** real npm publication (`NPM_TOKEN` absent; dry-run only).
- Known limitations: Blood is pre-alpha (snapshot `v0.0.28`); crypto/TLS
  unaudited; ownership checker gaps; no upstream PRs to `anomalyco/blood`;
  `blood-sync` CI dispatch is best-effort; release-notes extraction is not
  fence-aware; scanner heuristics accept residual false positives/negatives
  documented as known limitations.
