# Publishing and registering the skill

The repository is already published at
https://github.com/enerBydev/blood-Super-Skills (public). The aggregator repo
`enerBydev/MySuperSkills` tracks each SuperSkill as a git submodule. This guide
covers repository setup for forks/mirrors, automation permissions, Pages,
branch protection, aggregator registration, release flow and distribution.

## 1. Repository setup

The canonical repository already exists; no initial repository creation step is
required. For a fork, mirror or local checkout use generic paths (replace
`<owner>/<repo>` and `<local-dir>` as appropriate; do not rely on
machine-specific absolute paths):

```bash
git clone https://github.com/<owner>/<repo>.git <local-dir>
cd <local-dir>
```

The canonical repo is `enerBydev/blood-Super-Skills`; the repository owner
account needs `repo` and `workflow` scopes for `gh` commands used below.
Documentation lives in two separate repositories mounted as submodules
(`docs/public` public HTTPS, `docs/internal` private SSH). Each docs repo has
its own `main` branch, PRs and `FILE-MANIFEST.md`; changes are merged there
first and then pinned by exact commit in this repository (see
[RELEASE.md](../RELEASE.md)). `.gitmodules` declares `branch = main` for both
docs submodules and `update = none` for `docs/internal`, so recursive clones
(including Dependabot's shallow recursive clone) skip the private submodule;
initialize it explicitly when needed with
`git -c submodule.docs/internal.update=checkout submodule update --init docs/internal`.

## 2. Enable automated PRs for the sync workflow

In the repository: **Settings → Actions → General → Workflow permissions**

- Read and write permissions
- Allow GitHub Actions to create and approve pull requests

The sync workflow uses the built-in `GITHUB_TOKEN`. If your org disallows PR
creation by Actions, add a fine-grained PAT as secret `GH_TOKEN` and replace the
`GH_TOKEN` env in `blood-sync.yml`. `blood-sync.yml` opens PRs against
`develop`, uses the `knowledge-sync` label and maintains a `sync-failure`
issue; it has `actions: write` and dispatches `ci.yml` and `pr-policy.yml`
(`workflow_dispatch` with `pr_number`) after PR creation, and attempts
best-effort squash auto-merge with warnings if dispatch/auto-merge is
unavailable. Auto-merge (if desired) requires **Settings → General → Allow
auto-merge**; branch protection still enforces all required checks.

## 3. GitHub Pages

`docs.yml` audits `docs/public` and builds a Jekyll site from the public docs
submodule only (never `docs/internal`), deploying on pushes to `main`. Pages is
enabled with **Settings → Pages → Build and deployment → Source: GitHub
Actions** and the public site https://enerbydev.github.io/blood-Super-Skills/
returns HTTP 200 (v0.2.1 docs run `53292653580`; historical v0.2.0 docs run `53226579848`). For a fork/mirror, enable
Pages the same way before expecting a deployed site.

## 4. Branch protection

Branch protection is applied on `main` and `develop` (require pull request, no
force-push, no deletion, required status checks, `enforce_admins` false) with
the check names documented in [RELEASE.md](../RELEASE.md):

`verify (ubuntu-latest, node 20)`, `verify (ubuntu-latest, node 22)`,
`verify (ubuntu-latest, node 24)`, `verify (macos-latest, node 22)`, `coverage`,
`package`, `docs`, `bench`, `pr-policy` (plus `release-candidate` on the
temporary `staging` branch and `create-backmerge-pr` for the back-merge flow).

## 5. Register as a submodule in MySuperSkills

Canonical policy: the aggregator submodule path is `blood-Super-Skills`, its
tracked branch is **`main`**, and its gitlink pins the exact **release commit**
(not `develop`). For a release, pin the release commit after it is merged into
`main` (see [RELEASE.md](../RELEASE.md)); automation must never rely on a moving
branch tip. The `v0.2.0` aggregator commit `7b2a758` predates this policy
(submodule on `develop`); `v0.2.1` migrated it to branch `main` pinned to
release commit `3c4bcec` in aggregator commit `eb11cd5` (2027-01-02).

```bash
# run from the MySuperSkills repository root
git submodule add -b main https://github.com/enerBydev/blood-Super-Skills.git blood-Super-Skills
git config -f .gitmodules submodule.blood-Super-Skills.branch main
git add .gitmodules blood-Super-Skills
git commit -m "feat(blood): add blood-Super-Skills submodule"
```

`.gitmodules` gets a `[submodule "blood-Super-Skills"]` section with
`branch = main`. To update after a release:
`git -C blood-Super-Skills fetch origin && git -C blood-Super-Skills checkout <release-commit-sha>`,
then stage/commit the gitlink. The SuperSkill works directly from any checkout
without publishing steps because the installer uses absolute symlinks to the
checkout.

## 6. Release flow (v0.2.1 and later)

Branch model: `issue/*` branches merge into `develop` with squash; `staging`
is a temporary release-candidate branch created from `develop`; `main` only
receives `develop`, `staging` or `hotfix/*` PRs; the release PR `staging → main`
is merged with a **merge commit (not squash)** so `main` keeps `develop`
history; `develop` is then aligned to `main` by fast-forward (back-merge only
if fast-forward is unavailable). See
[adr/ADR-0006-branch-model.md](../adr/ADR-0006-branch-model.md) and
[RELEASE.md](../RELEASE.md).

Executed for `v0.2.1` on 2027-01-02: staging run `53292222963` succeeded;
release PR #41 merged with merge commit `3c4bcec` (label `policy-change`
required because promotion modified `.github/workflows/pr-policy.yml` relative
to old `main`; `pr-policy` passed); annotated tag `v0.2.1` pushed; release run
`53292697572` succeeded and published at 2027-01-02T11:47:04Z with verified
assets (tarball `blood-super-skills-0.2.1.tgz` 4,805,458 B, `SHA256SUMS`
196 B, SBOM 111,226 B, `sha256sum -c` OK); `develop` aligned fast-forward to
`main` (`main == develop == 3c4bcec`, CI run `53292659155` success); `staging`
deleted; `sync-main-to-develop.yml` did not trigger on the `GITHUB_TOKEN`-created
release event, but no back-merge was needed since `main == develop`.

1. Land changes through issue PRs into `develop` (CI must be green).
2. Create temporary `staging` from `develop` and let `staging.yml` run the full
   release-candidate gate, producing the `release-candidate` artifact.
3. Ensure `VERSION`, `package.json#version`, `.claude-plugin/plugin.json#version`
   and `knowledge/manifest.json#bundleVersion` are `0.2.1` (released on
   2027-01-02; `v0.2.0` was the historical previous release, version date
   2027-01-01, published 2027-01-02).
4. `CHANGELOG.md` has `## [0.2.1] - 2027-01-02` (Keep a Changelog), preserved
   `0.2.0`/`0.1.0` history and a non-empty `[Unreleased]` section.
5. Merge the release PR into `main` with a **merge commit (not squash)**. Tag
   `v0.2.1` and push the tag; `release.yml` validates the tag/version, runs the
   full gate, builds `blood-super-skills-0.2.1.tgz`, `SHA256SUMS` and
   deterministic `blood-super-skills-0.2.1.sbom.json`, extracts release notes
   from `CHANGELOG.md` with the fence-aware parser, creates the GitHub Release
   and verifies downloaded assets by sha256.
6. Align `develop` to `main` by fast-forward; if unavailable,
   `sync-main-to-develop.yml` opens the back-merge `main → develop` PR — merge
   it. Delete the temporary `staging` branch.
7. In `MySuperSkills`: update the `blood-Super-Skills` submodule (branch `main`)
   to the `v0.2.1` release commit and commit the new gitlink. Done for `v0.2.1`
   in aggregator commit `eb11cd5`, pinned to `3c4bcec`.
8. npm: `publish-npm.yml` stays in dry-run by default. `NPM_TOKEN` is
   configured, but publish run `53236039159` failed with EOTP/2FA and no npm
   package has been published; the operator must provide an OTP or a granular
   token with 2FA bypass. Publication is not part of the `v0.2.1` requirement.
9. Verify Dependabot recursive-clone behavior on `main` now that
   `docs/internal` has `update = none`. Verified for `v0.2.1`: on `main` commit
   `3c4bcec`, `github_actions` dynamic run `53292658331` succeeded (previous
   failure `53226587413`) and opened PR #42 (updates `.github/workflows/docs.yml`,
   3 additions / 3 deletions); `npm_and_yarn` dynamic run `53292658412` succeeded.
   Docs PR #5 was pinned (public `8c919a3`, internal `3fc8498`).

## 7. Trigger a knowledge sync immediately

```bash
gh workflow run blood-sync.yml -R enerBydev/blood-Super-Skills
# or notify from an external release watcher:
gh api repos/enerBydev/blood-Super-Skills/dispatches \
  -f event_type=blood-release -f client_payload[tag]=v0.0.31
```

## 8. Distribution to skill marketplaces (optional)

- Claude Code plugin marketplace: `.claude-plugin/marketplace.json` is included;
  add the repo to a marketplace index.
- OpenCode / generic Agent Skills: the `skills/` directory follows the standard
  layout; users run `./install.sh` or symlink into `~/.config/opencode/skills`.
- Cursor: `node tools/register-mcp.mjs cursor` writes `~/.cursor/mcp.json`;
  project installs also write `.cursor/rules/bloodlang.mdc`.
- npm: `package.json` is publish-ready (`blood-super-skills`), but no package
  has been published (404 on npm; EOTP/2FA blocker). The primary distribution
  is git/submodule/release tarball because the knowledge bundle is data-heavy.
