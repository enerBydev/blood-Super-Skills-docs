# ADR-0005 — Documentation federation with public and internal submodules

## Status

accepted — 2026-12-31 (amended 2027-01-02)

## Context

Product documentation must be public with the repository, while program
documentation (phases, issue catalog, quality gates, operations, risk register,
evaluation evidence) is internal and requires different access control. Keeping
both in one directory mixes visibility, history and review rules.

## Decision

Federate documentation into two git submodules of the main repository:

- `docs/public` → `https://github.com/enerBydev/blood-Super-Skills-docs.git`
  (HTTPS, public): requirements, architecture, API, testing, observability,
  harnesses, provenance, release, guides, reference, ADRs and `FILE-MANIFEST.md`.
- `docs/internal` → `git@github.com:enerBydev/blood-Super-Skills-docs-internal.git`
  (SSH, private): program, quality, operations, evidence, evaluation and
  `FILE-MANIFEST.md`.

The main repository keeps `docs/README.md` describing federation,
public/internal classification, initialization and pin-by-commit updates. Each
docs repo owns a 100% `FILE-MANIFEST.md`; manifest updates are committed in
that repo. Relative Markdown links may not cross docs repositories. Update order
is: merge in the docs repo first, then check out the exact commit in the
submodule and commit the new gitlink in the main repo. Automation must not use
`git submodule update --remote`; the gitlink is the source of truth.
`.gitmodules` declares `branch = main` for both docs submodules and
`update = none` for `docs/internal`, so recursive clones (including
Dependabot's shallow recursive clone) skip the private SSH repository and leave
the superproject clean; explicit opt-in is
`git -c submodule.docs/internal.update=checkout submodule update --init docs/internal`.
`scripts/audit-docs.mjs` (zero-dep) enforces URLs, manifests, links
(including local anchors, nested/balanced destinations and `docs/README.md`),
symlinks, required files and CommonMark-aware placeholder rules, with a
public-only mode for CI and `--require-internal` for full checks.

## Consequences

- Access control and history match visibility; internal docs are never required
  to build, install or test the public skill.
- Public-only clones and CI initialize only `docs/public` over HTTPS.
- Two extra PRs per documentation change plus a gitlink update in the main repo.
- Cross-repo links are forbidden; public docs reference internal topics only as
  text or not at all.
- The docs audit and governance tests must stay green in both repositories.
