# ADR-0006 — Branch model main, develop and temporary staging

## Status

accepted — 2026-12-31 (amended 2027-01-02)

## Context

The repository needed a predictable integration and release flow: isolated issue
work, an integration branch for multiple parallel issues, a release-candidate
verification point, and a stable release branch, with reviewable PRs and minimal
risk of direct pushes to release history.

## Decision

Adopt this topology:

- `issue/*` branches are created from `develop`, one per issue (plus matching
  branches in docs repos for documentation changes), and merged back to
  `develop` with squash merges.
- `develop` is the default integration branch; PRs to `develop` accept
  `issue-*`, `blood-sync/*`, `docs/*`, `dependabot/*` and `sync/*` (back-merge).
- `staging` is a **temporary** branch created on demand from `develop` for a
  release candidate. It never receives feature commits; CI runs the full
  release-candidate gate and uploads a `release-candidate` artifact.
- `main` receives only `develop`, `staging` or `hotfix/*` PRs and is the branch
  from which releases are tagged. The release PR `staging → main` is merged with
  a **merge commit (not squash)** so `main` contains the full `develop` history.
- After a release, `develop` is aligned to `main` by fast-forward; only when
  fast-forward is unavailable does `sync-main-to-develop.yml` open a back-merge
  PR `main → develop`.
- The `enerBydev/MySuperSkills` aggregator submodule (path `blood-Super-Skills`)
  tracks branch `main` pinned to the release commit, not `develop` (applied in
  `v0.2.1`: release merge commit `3c4bcec`, fast-forward alignment keeping
  `main == develop == 3c4bcec`, aggregator commit `eb11cd5` pinned to `3c4bcec`).
- PR titles follow Conventional Commits and bodies link an issue
  (`Closes #N`/`Refs #N`) except for bot PRs, which may omit the issue link but
  must follow topology.
- PR policy is enforced by `pr-policy.yml` / `scripts/check-pr-policy.mjs`
  (title, issue link, topology, workflow tamper guard, `workflow_dispatch`
  `pr_number` mode for bot-created PRs, realpath main-module guard) with
  real-git bootstrap simulations in tests. Branch protection is applied on
  `main` and `develop` with 9 required checks (`verify` Ubuntu Node 20/22/24,
  `verify` macOS Node 22, `coverage`, `package`, `docs`, `bench`, `pr-policy`),
  pull request required, force-push/deletion disabled and `enforce_admins`
  false; `release-candidate` applies on the temporary `staging` branch and
  `create-backmerge-pr` covers the fallback back-merge. Exact check names are
  listed in [RELEASE.md](../RELEASE.md).

## Consequences

- Release candidates are reproducible and separate from ongoing development.
- Feature work never targets `main` or `staging`.
- Policy scripts, tests and CI enforce the branch rules on every PR; branch
  protection on `main`/`develop` is applied and recorded as release evidence
  (workflows cannot change repository settings themselves).
- Docs repos use `main` as their target for docs PRs; docs changes are merged
  before the main gitlink pin.
- The temporary `staging` gate (`staging.yml`, job `release-candidate`) uploads
  the release-candidate artifact; creation/deletion is an operator operation.
- Hotfixes require a documented issue/hotfix branch and back-merge to `develop`;
  the bootstrap window before the policy workflow exists on a base branch is a
  recorded residual risk.
