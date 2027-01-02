# ADR-0007 — Two-agent dev/eval loop with a worktree per issue

## Status

accepted — 2026-12-31 (amended 2027-01-02)

## Context

AI-assisted changes can overclaim correctness, mix changes, touch unrelated
worktrees, or self-approve without independent verification. The program needs
traceable per-issue evidence, reproducible commands and an adversarial review
step, while keeping the main working copy and shared branches clean.

## Decision

Use a two-role loop with isolated worktrees:

- **Worktree per issue:** each issue is implemented in
  `blood-Super-Skills-worktrees/issue-<n>-<slug>` on branch
  `issue-<n>-<slug>` from `origin/develop`, with matching branches in
  `docs/public` and `docs/internal` (created from each docs repo's `main`).
- **Developer role:** implements only the issue contract in the assigned
  worktree, commits in each repository, updates docs manifests, runs self-tests
  and provides a handoff with commits, files, actual command output,
  limitations and evaluator notes. The developer never pushes, merges, opens
  PRs or changes settings.
- **Evaluator role:** works in a separate context (and verification checkout)
  with a fresh view, attacks links, manifests, claims, contradictions with real
  state, runs the acceptance commands, and returns a verdict with findings
  classified by severity (blocking vs non-blocking).
- **Loop:** dev → handoff → eval; blocking findings or failed acceptance return
  to the same dev branch, followed by a new eval round. Non-blocking residuals
  are recorded in the risk register. Only after PASS does the orchestrator
  merge docs first, pin gitlinks, and squash-merge the issue PR to `develop`
  (release PRs `staging → main` use a merge commit; aggregator `main` pins the
  release commit).
- **Model policy:** dev and eval roles use separate model assignments chosen by
  the operator; if a provider is unavailable the operator may approve a
  documented fallback, but roles, contexts and quality gates remain separate.

## Consequences

- Every change has an independent audit trail with reproducible evidence.
- Agents cannot push or alter remote settings; the orchestrator owns all remote
  operations.
- Worktree hygiene (clean status in all three repos) is part of the handoff.
- Evaluations may take multiple rounds; residual findings are tracked rather
  than hidden.
- Exact model names and fallback records are operational policy kept out of
  public docs.
