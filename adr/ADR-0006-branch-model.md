# ADR-0006 — Branch model main, develop and temporary staging

## Status

accepted — 2026-12-31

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
  from which releases are tagged.
- After a release, `main` is back-merged into `develop` via an automated PR.
- PR titles follow Conventional Commits and bodies link an issue
  (`Closes #N`/`Refs #N`) except for bot PRs, which may omit the issue link but
  must follow topology.
- PR policy is enforced by `pr-policy.yml` / `scripts/check-pr-policy.mjs`
  (title, issue link, topology, workflow tamper guard) with real-git bootstrap
  simulations in tests. Branch protection (required checks, no direct
  push/force-push/deletion) is applied by the operator/orchestrator with
  recorded evidence; exact check names are listed in [RELEASE.md](../RELEASE.md).

## Consequences

- Release candidates are reproducible and separate from ongoing development.
- Feature work never targets `main` or `staging`.
- Policy scripts, tests and CI enforce the branch rules on every PR; branch
  protection/rulesets remain an operator action with recorded evidence (workflows
  cannot change repository settings).
- Docs repos use `main` as their target for docs PRs; docs changes are merged
  before the main gitlink pin.
- The temporary `staging` gate (`staging.yml`, job `release-candidate`) uploads
  the release-candidate artifact; creation/deletion is an operator operation.
- Hotfixes require a documented issue/hotfix branch and back-merge to `develop`;
  the bootstrap window before the policy workflow exists on a base branch is a
  recorded residual risk.
