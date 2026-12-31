# Publishing and registering the skill

The repository is already published at
https://github.com/enerBydev/blood-Super-Skills (public). The aggregator repo
`enerBydev/MySuperSkills` tracks each SuperSkill as a git submodule. This guide
covers repository setup for forks/mirrors, sync automation, aggregator
registration, release flow and distribution.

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

## 2. Enable automated PRs for the sync workflow

In the repository: **Settings → Actions → General → Workflow permissions**

- Read and write permissions
- Allow GitHub Actions to create and approve pull requests

The sync workflow uses the built-in `GITHUB_TOKEN`. If your org disallows PR
creation by Actions, add a fine-grained PAT as secret `GH_TOKEN` and replace the
`GH_TOKEN` env in `blood-sync.yml`.

## 3. Register as a submodule in MySuperSkills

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

## 4. Release flow

Branch model: `issue/*` branches merge into `develop`; `staging` is a
temporary release-candidate branch created from `develop`; `main` only
receives `develop`, `staging` or `hotfix/*` PRs (see
[adr/ADR-0006-branch-model.md](../adr/ADR-0006-branch-model.md) and
[RELEASE.md](../RELEASE.md)). The current `0.1.0` state and the target
`v0.2.0` flow are documented in [RELEASE.md](../RELEASE.md); automation
workflows and branch protection are planned for `v0.2.0`.

1. Land changes through issue PRs into `develop` (CI must be green).
2. Build a release candidate on the temporary `staging` branch from `develop`
   and run the full release-candidate gate.
3. Bump `VERSION`, `package.json#version`, `.claude-plugin/plugin.json#version`
   and `knowledge/manifest.json#bundleVersion` together (currently `0.1.0`;
   `0.2.0` only at release).
4. Update `CHANGELOG.md` (Keep a Changelog; `[Unreleased]` until release, then
   `## [0.2.0] - 2026-12-31`).
5. Merge the release PR into `main`, tag `vX.Y.Z` and create a GitHub Release
   (target: tarball, `SHA256SUMS` and SBOM attached; committed `knowledge/`
   makes the repo self-contained). No npm publish is required for the release;
   the npm workflow is dry-run by default.
6. Back-merge `main` into `develop` and delete the temporary `staging` branch.
7. In `MySuperSkills`: update the `blood-Super-Skills` submodule (path
   `blood-Super-Skills`, branch `develop`) to the release commit merged and
   back-merged into `develop` and commit the new gitlink.

## 5. Trigger a knowledge sync immediately

```bash
gh workflow run blood-sync.yml -R enerBydev/blood-Super-Skills
# or notify from an external release watcher:
gh api repos/enerBydev/blood-Super-Skills/dispatches \
  -f event_type=blood-release -f client_payload[tag]=v0.0.29
```

## 6. Distribution to skill marketplaces (optional)

- Claude Code plugin marketplace: `.claude-plugin/marketplace.json` is included;
  add the repo to a marketplace index.
- OpenCode / generic Agent Skills: the `skills/` directory follows the standard
  layout; users run `./install.sh` or symlink into `~/.config/opencode/skills`.
- npm: `package.json` is publish-ready (`blood-super-skills`), but the primary
  distribution is git/submodule because the knowledge bundle is data-heavy.
