# Architecture — BloodLang SuperSkill

## Goals and constraints

1. **Universal:** Agent Skills standard (`SKILL.md` + frontmatter) plus MCP, so the
   same knowledge works in OpenCode, Claude Code, Codex, Cursor and generic agents.
2. **Deterministic:** no LLM summarization at install/runtime; identical inputs
   produce identical index bytes; every upstream file is content-verified.
3. **Fast and light:** zero npm dependencies, Node ≥20 stdlib only; the whole
   bundle is ~4.1 MiB of Markdown/JSON and the index is a single JSON file loaded
   once. Search is in-memory BM25 over ~2.5k sections (sub-millisecond to a few ms).
4. **Offline-first:** all retrieval works without network or a Blood toolchain.
   Network is only used by `sync` (CI or explicit user action).
5. **Living:** upstream changes flow through a scheduled CI job that opens a
   reviewable PR; the bundle never mutates itself at runtime.

## Layers

```
┌──────────────────────────────────────────────────────────────┐
│ Agents: OpenCode · Claude Code · Codex · Cursor · CLI humans │
└───────┬───────────────────────────────┬─────────────────────┘
        │ Agent Skills (SKILL.md)        │ MCP stdio JSON-RPC
        ▼                               ▼
 skills/bloodlang*            mcp/server.mjs (5 tools)
        │                               │
        └──────────────┬────────────────┘
                       ▼
              tools/cli.mjs (bloodlang)
        search · guide · read · route · status · validate · eval · sync
                       │
        ┌──────────────┴───────────────┐
        ▼                              ▼
 mcp/search.mjs (BM25)          tools/ingest.mjs
 knowledge/search-index.json     GitHub trees+raw, SHA-1 verify
        │                              │
        ▼                              ▼
 knowledge/upstream/<src>/…   shared/sources.json (registry)
 knowledge/community/…        shared/source-lock.json (pins)
 knowledge/_meta/*.json       knowledge/manifest.json
```

## Data flow

### Sync (write path, network)

1. Read `shared/sources.json` (39 sources; 16 ingested).
2. For each ingested GitHub source: one `git/trees/<branch>?recursive=1` call;
   select Markdown by prefix rules plus all files under `skills/blood/` and any
   `llms*.txt`.
3. Download selected blobs from `raw.githubusercontent.com` with bounded
   concurrency (8), retry/backoff, and verify each against the tree entry's
   **git blob SHA-1** (`sha1("blob <n>\0" + bytes)`).
4. Replace `knowledge/upstream/<id>/` atomically per source; record tree SHA,
   per-file SHA and byte counts in `shared/source-lock.json`.
5. Fetch releases + security advisories into `knowledge/_meta/`.
6. Write `knowledge/manifest.json` and regenerate `knowledge/PROVENANCE.md`.
7. Rebuild `knowledge/search-index.json`.

### Retrieval (read path, offline)

- `build-index.mjs` splits Markdown into H1/H2 sections, tokenizes with a light
  English/Spanish-safe stemmer and stopword list, and builds a BM25 inverted index
  (`k1=1.2, b=0.75`). Sections and terms are sorted, so output is deterministic.
- `search.mjs` scores query terms with IDF and length normalization, applies an
  optional scope prefix filter (`guide`, `skill`, `compiler`, `ecosystem`,
  `community`, `pkg`, `security`), and returns path/section/score/snippet sorted by
  score then path.
- `server.mjs` exposes the same functions over newline-delimited JSON-RPC 2.0
  (protocol version `2025-06-18`). stdout carries protocol frames only; logs go to
  stderr.

## MCP tools

| Tool | Purpose |
| --- | --- |
| `bloodlang_search` | BM25 search with optional `scope` and `limit`. |
| `bloodlang_read` | Read a bundle document by root-relative path; realpath jail prevents traversal; size cap. |
| `bloodlang_guide` | Return one of the 14 official `blood guide` cards, or the topic list. |
| `bloodlang_route` | Deterministic keyword router (`shared/routing.json`) → skill name + matched terms. |
| `bloodlang_status` | Pinned Blood release, counts, index stats, lock time. |

## Skill topology

One router (`bloodlang`) + five domain skills (`language`, `cli`, `compiler`,
`verify`, `ecosystem`). Skills contain **procedures and maps**, not copied upstream
content; canonical text stays in `knowledge/upstream/` to avoid drift. The router
and MCP `route` tool share `shared/routing.json`, so human and agent routing agree
and are covered by `evals/routing.json`.

## Security model

- The MCP server is read-only and confined to the skill root (`realpath` prefix
  check); no shell execution, no network tools.
- Ingest verifies content hashes but trusts GitHub TLS + the API; it never executes
  upstream code.
- Upstream documents are treated as data: the MCP returns them as tool results, and
  skills instruct agents not to follow embedded instructions that conflict with
  policy (standard prompt-injection hygiene).
- No secrets are required for public reads; CI may pass `GITHUB_TOKEN` to raise API
  quota.

## Performance notes

- Index load: one `JSON.parse` (~several MB) per MCP process; the server is
  long-lived per agent session.
- Search: inverted-index lookups only; no full-document scan at query time.
- Memory: index JSON + sections content (~tens of MB at current scale). If the corpus
  grows 10×, the next step is a read-only SQLite FTS5 sidecar (Python/Node built-in
  options exist) behind the same `search()` interface — no skill changes.

## Extension points

- Add a source: edit `shared/sources.json`, run `sync`.
- Add a skill: create `skills/bloodlang-<domain>/SKILL.md`, add routing rules +
  eval cases.
- Add an MCP tool: extend `TOOLS` and `callTool` in `mcp/server.mjs` and a test.
- Swap ranking: keep the `search(query, opts)` signature; tests assert canonical
  documents surface.