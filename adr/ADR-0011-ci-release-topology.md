# ADR-0011 — CI matrix, PR policy, temporary staging promotion and tag-triggered release engineering

## Status

accepted — 2027-01-01 (amended 2027-01-02)

## Context

The repository needed enforced quality gates across supported Node versions and
platforms, predictable PR/branch rules, a temporary release-candidate gate,
secure automation (minimal permissions, pinned actions, no private docs in
public CI), reproducible release artifacts with checksums/SBOM, and honest
non-goals such as real npm publishing without credentials.

## Decision

- **Integral CI (`ci.yml`):** triggers push/PR to `main`/`develop` and dispatch;
  read-only permissions; concurrency; checkout without submodules then
  `git submodule update --init docs/public` (HTTPS public only; never
  `docs/internal`); jobs `verify` (Ubuntu Node 20/22/24 + macOS Node 22 running
  tests, validate, eval --check --holdout, index --check, verify, scan --strict,
  audit:files, docs:audit:public, advisory monitor + artifact), `coverage`
  (Node 24, thresholds), `package` (smoke + tarball/SHA256SUMS artifact),
  `docs` (public-only audit; asserts internal docs absent), `bench` (measure +
  `--check`, artifact).
- **PR policy (`pr-policy.yml` + `scripts/check-pr-policy.mjs`):** Conventional
  Commits title, issue link for human PRs outside code/comments (bots exempt but
  topology applies), branch topology (`develop` accepts `issue-*`,
  `blood-sync/*`, `docs/*`, `dependabot/*`, `sync/*`; `main` only `develop`,
  `staging`, `hotfix/*`; `staging` rejects PRs; other bases rejected), workflow
  tamper guard requiring `policy-change` label for edits to `pr-policy.yml`;
  runs the trusted base script with same-repo bootstrap fallback only when the
  base lacks it (fork PRs refused); supports `workflow_dispatch` with required
  `pr_number` input resolving the PR event via `gh api` against the trusted base
  checkout; realpath main-module guard prevents silent no-op under symlinked
  paths.
- **Temporary staging (`staging.yml`):** `staging` is created on demand from
  `develop`, runs the release-candidate gate (tests, validate, eval --check
  --holdout, index --check, verify, scan --strict, audit:files, docs audit public,
  version check when present, package smoke, `npm pack` + `SHA256SUMS`) and
  uploads the `release-candidate` artifact; deleted after promotion.
  `sync-main-to-develop.yml` opens the `main → develop` back-merge PR after a
  non-prerelease GitHub release (or dispatch).
- **Living automation:** `blood-sync.yml` (PR to `develop` with full gate
  including allowlist auto-heal via `tools/sync-heal.mjs`, `knowledge-sync`
  label, `sync-failure` issue; `actions: write`; dispatches `ci.yml` and
  `pr-policy.yml` with `pr_number` and attempts best-effort squash auto-merge),
  daily `monitor.yml` (freshness plus upstream core release check via
  `scripts/check-upstream-release.mjs`, staleness issue, `monitor-report`
  artifact), weekly `benchmark.yml` (artifact), `docs.yml` (public docs Pages
  build/deploy on `main`), `codeql.yml`, `scorecard.yml`,
  `dependency-review.yml` (read-only; skips the review action with an explicit
  notice while `package.json` declares zero dependencies and runs
  `fail-on-severity: high` once dependencies are added), Dependabot (recursive
  clones skip `docs/internal` because `.gitmodules` sets `update = none`; both
  docs submodules declare `branch = main`); all actions pinned to 40-hex SHAs.
  Permissions are least privilege at workflow/job scope: read-only top-level for
  CI, PR policy, staging, benchmark, docs, CodeQL, Scorecard, dependency-review
  and publish-npm; write scopes only where required (`blood-sync`
  contents/pull-requests/issues/actions, `monitor` issues, `release` contents,
  `sync-main-to-develop` contents/pull-requests, `docs` deploy pages + id-token,
  `codeql` analyze security-events, `scorecard` analysis security-events +
  id-token, `publish-npm` publish job id-token only).
- **Release engineering (`check-version.mjs`, `release.yml`,
  `publish-npm.yml`):** `check-version` enforces four carriers, changelog
  section (fence-aware) and non-empty Unreleased + `--tag`; `release.yml` runs on
  tags `v*`/dispatch, checks out the tag, runs full gate + coverage + package
  smoke, builds tarball, sorted `SHA256SUMS` and deterministic SBOM JSON, extracts
  release notes from CHANGELOG with the fence-aware `extractReleaseNotes` parser,
  creates the GitHub Release and verifies downloaded assets by sha256.
  `publish-npm.yml` is manual dry-run by default; real publish uses `NPM_TOKEN`
  and job-scoped `id-token: write`, currently blocked by EOTP/2FA (no npm package
  published, 404; operator action pending). Branch protection is applied on `main` and
  `develop` with 9 required checks; the release PR `staging → main` uses a merge
  commit (not squash), `develop` is aligned to `main` by fast-forward (back-merge
  only if unavailable), and the aggregator tracks branch `main` pinned to the
  release commit. The `v0.2.1` release executed this topology: tag/release on
  merge commit `3c4bcec`, release run `53292697572`, `main == develop == 3c4bcec`,
  aggregator `eb11cd5` pinned to `3c4bcec`, and live Dependabot verification on
  `main` (run `53292658331` success, PR #42 opened).

## Consequences

- Every PR to `develop`/`main` runs the same quality gates on supported
  runtimes; public CI never needs SSH or secrets.
- Branch protection (9 required checks on `main` and `develop`) and Pages are
  applied; the workflows provide exact check names for required status checks.
- Release tags stay a human decision (workflow never creates tags), artifacts are
  reproducible and verified, and npm publication is decoupled from the GitHub
  release.
- Known limitations (sync CI dispatch and auto-merge best-effort, semantic QA
  drift requiring curation, hotfix bootstrap window, npm EOTP/2FA blocker) are
  documented as known limitations; live Dependabot re-evaluation on `main` was
  completed for `v0.2.1` (run `53292658331` success, PR #42 opened).
