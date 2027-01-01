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
[RELEASE.md](../RELEASE.md)).

## 2. Enable automated PRs for the sync workflow

In the repository: **Settings → Actions → General → Workflow permissions**

- Read and write permissions
- Allow GitHub Actions to create and approve pull requests

The sync workflow uses the built-in `GITHUB_TOKEN`. If your org disallows PR
creation by Actions, add a fine-grained PAT as secret `GH_TOKEN` and replace the
`GH_TOKEN` env in `blood-sync.yml`. `blood-sync.yml` opens PRs against
`develop`, uses the `knowledge-sync` label and maintains a `sync-failure`
issue; its `gh workflow run ci.yml` dispatch on the sync branch is best-effort
without `actions: write` (a warning is logged and the PR can be validated via
workflow dispatch or re-run).

## 3. Enable GitHub Pages (optional but part of release operations)

`docs.yml` audits `docs/public` and builds a Jekyll site from the public docs
submodule only (never `docs/internal`), deploying on pushes to `main`. Before
expecting a deployed site, the repository owner must enable it:
**Settings → Pages → Build and deployment → Source: GitHub Actions**. Pages is
not enabled automatically by merging the workflow; record enablement in the
release operations notes when done.

## 4. Apply branch protection

Configure branch protection/rules for `main` and `develop` (require pull
request, no force-push, no deletion, required status checks) with the check names
documented in [RELEASE.md](../RELEASE.md):

`verify (ubuntu-latest, node 20)`, `verify (ubuntu-latest, node 22)`,
`verify (ubuntu-latest, node 24)`, `verify (macos-latest, node 22)`, `coverage`,
`package`, `docs`, `bench`, `pr-policy` (plus `release-candidate` on the
temporary `staging` branch and `create-backmerge-pr` for the back-merge flow).

## 5. Register as a submodule in MySuperSkills

Canonical policy: the aggregator submodule path is `blood-Super-Skills`, its
tracked branch is `develop`, and its gitlink pins an exact commit on
`develop`. For a release, pin the release commit after it is merged and
back-merged into `develop` (see [RELEASE.md](../RELEASE.md)); automation must
never rely on a moving branch tip.

```bash
# run from the MySuperSkills repository root
git submodule add -b develop https://github.com/enerBydev/blood-Super-Skills.git blood-Super-Skills
git config -f .gitmodules submodule.blood-Super-Skills.branch develop
git add .gitmodules blood-Super-Skills
git commit -m "feat(blood): add blood-Super-Skills submodule"
```

`.gitmodules` gets a `[submodule "blood-Super-Skills"]` section with
`branch = develop`. The SuperSkill works directly from any checkout without
publishing steps because the installer uses absolute symlinks to the checkout.

## 6. Release flow (v0.2.0 and later)

Branch model: `issue/*` branches merge into `develop`; `staging` is a
temporary release-candidate branch created from `develop`; `main` only
receives `develop`, `staging` or `hotfix/*` PRs (see
[adr/ADR-0006-branch-model.md](../adr/ADR-0006-branch-model.md) and
[RELEASE.md](../RELEASE.md)).

1. Land changes through issue PRs into `develop` (CI must be green).
2. Create temporary `staging` from `develop` and let `staging.yml` run the full
   release-candidate gate, producing the `release-candidate` artifact.
3. Ensure `VERSION`, `package.json#version`, `.claude-plugin/plugin.json#version`
   and `knowledge/manifest.json#bundleVersion` are `0.2.0` (synchronized in the
   v0.2.0 release flow).
4. `CHANGELOG.md` has `## [0.2.0] - 2027-01-01` (Keep a Changelog) and a
   non-empty `[Unreleased]` section.
5. Merge the release PR into `main` (squash). Tag `v0.2.0` and push the tag;
   `release.yml` validates the tag/version, runs the full gate, builds the
   tarball `blood-super-skills-0.2.0.tgz`, `SHA256SUMS` and deterministic
   `blood-super-skills-0.2.0.sbom.json`, extracts release notes from
   `CHANGELOG.md`, creates the GitHub Release and verifies downloaded assets by
   sha256.
6. `sync-main-to-develop.yml` opens the back-merge `main → develop` PR; merge
   it and delete the temporary `staging` branch.
7. In `MySuperSkills`: update the `blood-Super-Skills` submodule (path
   `blood-Super-Skills`, branch `develop`) to the release commit merged and
   back-merged into `develop` and commit the new gitlink.
8. npm: `publish-npm.yml` stays in dry-run by default. Real publication requires
   repository secret `NPM_TOKEN` (not configured) and is not part of the
   `v0.2.0` requirement.

## 7. Trigger a knowledge sync immediately

```bash
gh workflow run blood-sync.yml -R enerBydev/blood-Super-Skills
# or notify from an external release watcher:
gh api repos/enerBydev/blood-Super-Skills/dispatches \
  -f event_type=blood-release -f client_payload[tag]=v0.0.29
```

## 8. Distribution to skill marketplaces (optional)

- Claude Code plugin marketplace: `.claude-plugin/marketplace.json` is included;
  add the repo to a marketplace index.
- OpenCode / generic Agent Skills: the `skills/` directory follows the standard
  layout; users run `./install.sh` or symlink into `~/.config/opencode/skills`.
- Cursor: `node tools/register-mcp.mjs cursor` writes `~/.cursor/mcp.json`;
  project installs also write `.cursor/rules/bloodlang.mdc`.
- npm: `package.json` is publish-ready (`blood-super-skills`), but the primary
  distribution is git/submodule because the knowledge bundle is data-heavy; no
  npm package is published for `v0.2.0`.
