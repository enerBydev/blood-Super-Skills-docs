# ADR-0001 — Router and domain skills with shared deterministic routing

## Status

accepted — 2026-12-31

## Context

Blood is a large, fast-moving pre-alpha ecosystem spanning the language,
ownership/effects, CLI and packages, the compiler and its contribution process,
verification/security, and satellite projects (Bloodshot, Switchblade, Bleed,
Blood Web, Thorn, benchmarks, community lists). Loading every domain procedure
into an agent context at once is expensive and encourages drift from upstream
sources.

## Decision

Provide one router skill (`bloodlang`) plus five domain skills
(`bloodlang-language`, `bloodlang-cli`, `bloodlang-compiler`,
`bloodlang-verify`, `bloodlang-ecosystem`), plus a Spanish router
(`SKILL.es.md`). Skills are thin procedure/map layers pointing to canonical
upstream files in `knowledge/upstream/`. Routing is deterministic and shared:
both the CLI `bloodlang route` and the MCP tool `bloodlang_route` read
`shared/routing.json`, with word-boundary keyword matching and weighted scores.
`evals/routing.json` (118 cases, including a `context_gate` that suppresses
generic keyword matches for foreign tech stacks without Blood markers),
`evals/golden-qa.json` (75 cases) and `evals/holdout.json` (8 routing + 8 QA
held out for generalization) cover the behavior with schema 2 baselines
(golden 193/193, MRR 0.879333; holdout 16/16). The decision extends the base skill topology
to the six canonical skills described in
[ARCHITECTURE.md](../architecture/ARCHITECTURE.md).

## Consequences

- Agents load only the router plus the domain skill they need (progressive
  disclosure).
- Human and agent routing cannot diverge because there is one rule file.
- New domains require a skill directory, routing rules, eval cases and manifest
  updates.
- Skills must not copy upstream prose; they link to bundle paths to reduce drift.
- Adding or renaming a skill or MCP tool is a SemVer MAJOR change (see
  [RELEASE.md](../RELEASE.md)).
