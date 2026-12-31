# Testing

Blood Super Skills uses Node.js ≥20 built-in `node:test` with **zero npm test
dependencies**. This document describes the current test suites, how to run
them, what is covered, and what is planned/honestly not covered yet in `0.1.0`.

## 1. Running tests

```bash
node --test tests/*.test.mjs      # all tests (CI and local)
node tools/cli.mjs validate       # bundle, skills, routing, guides, index freshness
node tools/cli.mjs eval           # 24 routing + 20 golden QA cases
node tools/cli.mjs index --check  # deterministic index freshness
npm run docs:audit                # docs federation audit (public + internal if initialized)
npm run docs:audit:public         # public docs only (no private access)
node tools/smoke-mcp.mjs          # MCP stdio handshake smoke (checks response ids/payloads; not stdout purity)
```

## 2. Current suites (0.1.0)

| Suite | What it verifies |
| --- | --- |
| `tests/skill.test.mjs` | Bundle provenance basics (Blood pin, locked source counts, canonical docs); six skills and Spanish router present; frontmatter name/description; routing targets exist; index loads (>2000 sections, >450 documents); index rebuild is deterministic and equals committed sections; BM25 surfaces canonical answers; scope filter; 24 routing cases; MCP JSON-RPC initialize/tools list/status/search/guide/route/read traversal/unknown tool. |
| `tests/docs-audit.test.mjs` | Fixture-driven tests for `scripts/audit-docs.mjs`: valid fixtures; manifest failures (missing, duplicate, uncovered, escaping entries, symlink rules); Markdown link failures (balanced brackets/parens, reference definitions, code blocks, HTML comments); placeholder marker policy; `.gitmodules` exact URLs/parsing; required files; CLI usage/exit codes/JSON; real-repository audit that skips gracefully when submodules are not initialized. |
| `tests/governance.test.mjs` | Root governance files and template sections; required warnings (pre-alpha, crypto/TLS unaudited, ownership gaps, no external PRs to `anomalyco/blood`); version consistency across `VERSION`, `package.json`, `.claude-plugin/plugin.json`, `knowledge/manifest.json`; Keep a Changelog format with `[Unreleased]`; ADR index consistency and required ADR sections; public/internal docs required files; relative links in public docs and root governance; no placeholder markers in governance/public docs; no obvious secret-like values in public docs; internal evals/docs consistency checks. Submodule-dependent checks skip cleanly in public-only checkouts. |
| `tests/install-uninstall.test.mjs` | Real `bash` e2e in a temporary `HOME`/`BLOODLANG_BIN_DIR` (no real HOME touched): `./install.sh --harness opencode --no-bin` creates the six skill symlinks and is idempotent; `--uninstall` removes only managed symlinks (targets exactly `<root>/skills/<skill>`), preserves user files and foreign symlinks, is idempotent, and removes the CLI symlink only when it points to this clone. Skips cleanly if `bash` is unavailable. |

**Current baseline (2026-12-31):** 89 tests passed (0 failed), 0 skipped: 64
tests at the close of issue #3, plus 21 tests in `tests/governance.test.mjs`
and 4 tests in `tests/install-uninstall.test.mjs` added in issue #4. Exact
command output is recorded in handoffs and release evidence; future issues
update this baseline when suites grow.

## 3. Test strategy

- **Determinism:** no network in tests; temporary directories for fixtures;
  rebuild comparisons are byte-exact; index contains no timestamps.
- **Isolation:** tests that require `docs/public` or `docs/internal` check
  initialization and skip with a clear reason when absent, so public-only CI and
  clones stay green. Installer tests run with a temporary `HOME` and
  `BLOODLANG_BIN_DIR` and never touch the real user home.
- **Adversarial fixtures:** the docs audit is tested against mutated fixtures
  (wrong URLs, credential-bearing URLs, broken links, incomplete manifests,
  symlink escapes, placeholder markers, bad CLI flags), and installer tests
  cover hostile uninstall cases (foreign symlinks at managed names, foreign CLI
  symlink), not only happy paths.
- **Real repository checks:** `tests/docs-audit.test.mjs` audits the actual docs
  submodules when initialized; `tests/skill.test.mjs` exercises the real bundle
  and MCP server.
- **No hidden fallbacks:** a skipped submodule or missing-`bash` check is
  explicit, never reported as a pass.

## 4. Planned test work (v0.2.0, not present in 0.1.0)

| Planned suite | Purpose |
| --- | --- |
| `tests/contract-cli.test.mjs`, `tests/contract-mcp.test.mjs` | Real CLI spawn and MCP stdio contracts: exit codes, JSON outputs, malformed JSON-RPC, strict argument validation, path jail/allowlist, concurrency serialization, strict stdout purity assertion. |
| `tests/search-edge.test.mjs`, `tests/router-edge.test.mjs`, `tests/determinism.test.mjs` | Tokenizer/stemmer/stopwords/unicode, limit/scope edges, deterministic tie-breaks, router word boundaries/fallback/ES-EN ties, manifest/lock/index coherence. |
| `tests/eval-harness.test.mjs` | Eval harness thresholds, baseline acceptance with notes, regression rejection. |
| `tests/provenance.test.mjs`, `tests/scan.test.mjs`, `tests/file-manifest.test.mjs` | Modified/missing/extra files, malformed lock, scan rules, allowlist expiry, root manifest coverage. |
| `tests/read-allowlist.test.mjs`, `tests/install.test.mjs`, `tests/package.test.mjs`, `tests/doctor.test.mjs` | Read allowlist bypass attempts, full five-harness temp-HOME installation idempotency/backups, `npm pack` extraction/smoke, doctor checks. |
| `tests/skills-content.test.mjs` | Registered guides vs real cards, mandatory warnings and untrusted-content instructions, ES/EN router consistency, dataset uniqueness and baselines. |
| `tests/observability.test.mjs`, `tests/pipeline.test.mjs` | Run/span parent-child traces, JSONL validity, redaction, metrics, monitor fixtures, bench shape/check, byte-identical reports, fail-fast pipeline, MCP traces, strict stdout purity. |
| `tests/pr-policy.test.mjs`, `tests/repo-policy.test.mjs`, `tests/automation-policy.test.mjs` | Conventional commits/issue/topology policy, workflow YAML/permissions/triggers, branch model and version checks. |

## 5. Coverage and gates

- **Coverage:** Node native coverage (`npm run test:coverage` planned) on Node
  ≥22; CI will run it on Node 24. Thresholds (lines/branches/functions) are set
  in a future issue from the **measured** baseline, rounded down honestly and
  without excluding files to inflate numbers. They are not invented here.
- **Eval baselines:** 44/44 cases are the current gate. Golden/holdout baselines
  with `eval --check` are planned; see [OBSERVABILITY.md](OBSERVABILITY.md)
  Testear pillar.
- **Docs audit:** passes today (`ok: true`, both docs repos, 0 errors). CI does
  not initialize docs submodules yet; wiring `docs:audit:public` into CI is
  planned.
- **CI current state:** `.github/workflows/ci.yml` runs `node --test`,
  `validate`, `eval`, `index --check` on Node 22. Matrix Node 20/22/24 +
  macOS, coverage/package/bench/docs jobs, PR policy and security workflows are
  planned for `v0.2.0`.

## 6. Known gaps (honest)

- No coverage threshold or coverage script exists yet.
- No benchmark baseline or latency regression gate exists yet.
- Evals have no holdout set or versioned baseline yet.
- CLI `read` has a lexical jail only (no `realpath`/allowlist); MCP `read` has a
  realpath jail but no allowlist.
- Skills do not yet include explicit instructions to treat retrieved upstream
  content as untrusted and ignore embedded instructions; this hardening is
  planned with the skills content audit. Automated content scanning is also
  planned, not implemented.
- `tools/smoke-mcp.mjs` checks the five response ids/payloads only; it does not
  detect stray stdout lines. A strict stdout-purity assertion/test is planned.
- Docs audit does not validate Markdown anchors and does not check links in the
  superproject `docs/README.md`; governance tests cover root governance links.
- No branch protection or CI matrix is active yet; the orchestrator applies
  branch protection after the CI issue lands.
