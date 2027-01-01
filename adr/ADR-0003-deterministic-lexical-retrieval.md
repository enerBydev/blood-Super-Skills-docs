# ADR-0003 — Deterministic lexical retrieval without embeddings

## Status

accepted — 2026-12-31

## Context

The skill needs fast offline retrieval over a version-pinned Markdown corpus
with reproducible results and no external services. Embedding models or LLM
summaries would require network/credentials, add dependencies, break
determinism and blur provenance. The corpus is currently 491 files and 2530
sections, small enough for an in-memory index.

## Decision

Build a deterministic BM25 index over Markdown sections split on H1–H3 headings:

- `mcp/build-index.mjs` sections documents, tokenizes with a light
  English/Spanish-safe stemmer and stopword list, sorts sections and terms, and
  writes `knowledge/search-index.json` with `k1=1.2`, `b=0.75`, no timestamps.
- `mcp/search.mjs` scores with IDF and length normalization, filters by scope
  (`all`, `guide`, `skill`, `compiler`, `ecosystem`, `community`, `pkg`,
  `security`), clamps results 1–50, and sorts by score then path/section.
- `bloodlang index --check` rebuilds in memory and compares sections/terms/totals
  with the committed index; the determinism test asserts byte-identical
  sections.
- No embeddings, no LLM summarization, no remote search service.

## Consequences

- Identical inputs produce identical index bytes and ranking order; tests can
  assert canonical answers surface.
- Retrieval quality is bounded by lexical matching; golden QA (75) and holdout
  (8 QA) evals measure it with schema 2 baselines (MRR 0.876889 / 1, recall@k 1)
  and guard regressions via `eval --check --holdout`.
- Index load is on demand per search/tool call: `mcp/search.mjs` calls
  `loadIndex()` on each `search()` when no index is supplied (the MCP server
  supplies none); caching/one-load per process remains an extension point, and
  `bench` (`index_load`, `mcp_message`) protects latency against regression.
  Memory grows with the corpus. If the corpus grows ~10×, the escape hatch is a
  read-only SQLite FTS5 sidecar behind the same `search()` interface, preserving
  the contract.
- Contributors must not introduce non-deterministic data (timestamps, unordered
  maps) into indexed sections or result ordering.
