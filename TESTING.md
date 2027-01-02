# Testing

Blood Super Skills uses Node.js ≥20 built-in `node:test` with **zero npm test
dependencies**. This document describes the 0.2.1 suites, commands, CI matrix,
coverage gate, eval harness, package smoke and adversarial bootstrap tests.

## 1. Running tests

```bash
npm test                          # node --test tests/*.test.mjs (Node >=20)
npm run test:coverage             # built-in coverage gate (Node >=22; CI Node 24)
node tools/cli.mjs validate       # bundle, skills, routing, guides, verify, index freshness
node tools/cli.mjs eval --check --holdout   # routing + golden QA + holdout vs baselines
node tools/cli.mjs index --check  # deterministic index freshness
npm run verify                    # full offline provenance (525/525 files)
npm run scan:strict               # untrusted-content scan + SHA-pinned allowlist
npm run audit:files               # root FILE-MANIFEST.md coverage audit
npm run docs:audit                # docs federation audit (public + internal if initialized)
npm run docs:audit:public         # public docs only (no private access)
npm run docs:audit:internal       # require both public and internal docs
npm run package:smoke             # real npm pack + extract + packaged CLI/MCP smoke
node tools/smoke-mcp.mjs          # MCP handshake + strict stdout purity/stderr/close
node scripts/check-version.mjs    # version carriers + CHANGELOG section
node scripts/check-version.mjs --tag v0.2.1 --json
node tools/sync-heal.mjs --dry-run --json   # inspect allowlist healing without writing
```

## 2. Current baseline (0.2.1)

| Configuration | Result |
| --- | --- |
| Both docs submodules initialized (`docs/public` + `docs/internal`) | **402 tests pass**, 0 fail, 0 skip |
| No docs submodules | 389 pass + 13 explicit skips |
| Public docs only (`docs/public`) | 395 pass + 7 explicit skips |
| CI matrix | Ubuntu Node 20, 22, 24 + macOS Node 22 (`verify` job); coverage/package/bench on Node 24; docs on Node 22 |
| Coverage gate | thresholds 90% lines / 80% branches / 92% functions met; stored measured baseline 7492/7993 lines = 93.73%, 2744/3234 branches = 84.85%, 540/563 functions = 95.91%; reruns vary around 93.75% lines / 85.02% branches / 95.93% functions over 22 instrumented files (Node ≥22); 3 coverage-gate tests skip on Node <22 |
| Eval gate | golden 118 routing + 75 QA = 193/193 (MRR 0.879333, recall@k 1); holdout 8 routing + 8 QA = 16/16 (MRR 1); `eval --check --holdout` passes (209 total executed with holdout) |
| Provenance/scan/audit | verify 525/525 files (16 sources, 4,864,726 bytes); scan 526 files / 7 allowlisted / 0 unresolved / 0 stale; audit:files 126 rows over 126 tracked files (525 upstream excluded) |
| Snapshot | Blood `v0.0.30`, 12 core releases, 44 advisories, 514 indexed documents, 2636 sections, 32,001 terms, 18 guide cards |
| Package smoke | real `npm pack` → extracted tarball; excludes `docs/internal`, tests, evals, reports, `.git`, backups, author-local paths; runs packaged CLI + MCP |

Explicit skips are reported honestly by `node:test`: docs-dependent suites skip
when docs submodules are absent, coverage-gate tests skip on Node <22, and the
PyYAML workflow parse checks skip only if `python3` with PyYAML is unavailable
(CI/development environments have PyYAML or equivalent static checks still run).

## 3. Test suites

| Suite | What it verifies |
| --- | --- |
| `tests/skill.test.mjs` | Bundle provenance basics (Blood pin, locked source counts, canonical docs); six skills and Spanish router; frontmatter name/description; routing targets; index loads; deterministic rebuild; BM25 canonical answers and scope filter; routing evals; MCP framing basics. |
| `tests/skills-content.test.mjs` | Mandatory warnings and untrusted-content rule in skills; registered guide topics vs real cards (18 incl. `tui`); routing/golden/holdout dataset uniqueness and Jaccard separation; baselines. |
| `tests/contract-cli.test.mjs` | Real CLI spawn contracts: commands, exit codes, JSON outputs, bounds, unknown flags, `--`, help/sync/mcp argument rejection, status/index/validate/route. |
| `tests/contract-mcp.test.mjs` | MCP JSON-RPC validation (`-32700`/`-32600`/`-32601`/`-32602`), tool schemas, read jail, strict bounds, unknown arguments, notifications, serialization. |
| `tests/read-allowlist.test.mjs` | MCP and CLI read allowlist, traversal/absolute/backslash/NUL/directory/symlink bypass attempts, disallowed roots, bounds 1..2000/1..50/≤64/≤512, maxChars differences, help/sync/mcp flags. |
| `tests/search-edge.test.mjs`, `tests/router-edge.test.mjs`, `tests/determinism.test.mjs` | Tokenizer/stemmer/stopwords/Unicode, limit/scope edges, index structural validation, deterministic tie-breaks; router word boundaries/fallback/ES-EN ties and `context_gate` for foreign tech stacks; manifest/lock/index/evals determinism. |
| `tests/eval-harness.test.mjs`, `tests/eval-pipe.test.mjs` | Eval metrics, schema 2 baselines, per-case recall@k/reciprocalRank, holdout strictness/duplicates, `--accept --note`, `--override --reason` restrictions; baseline-invalid vs baseline-missing distinctions; large piped JSON flush on failing paths. |
| `tests/coverage-gate.test.mjs` | Coverage baseline consistency, thresholds, exclusions/reasons, instrumentation drift, fail-closed runner, env injection rejection (skips on Node <22). |
| `tests/provenance.test.mjs` | SHA-1 verification, tampering/missing/extra/symlink/stray top-level, unsafe source ids, malformed lock/manifest/`_meta`, unreadable-file structured errors, coherence errors. |
| `tests/scan.test.mjs` | Every scan rule, NFKC/NFKD/homoglyph/format-char normalization, continuations, split-token pass, remote-exec wrappers, global secret redaction, fail-closed roots, allowlist expiry/stale, strict CLI exit codes. |
| `tests/autonomy-sync.test.mjs` | Self-healing allowlist (`tools/sync-heal.mjs`): re-pin existing entries, remove obsolete entries, never add new findings; `scripts/check-upstream-release.mjs` core-release pagination/filtering and freshness comparison; `blood-sync.yml` PR dispatch/auto-merge policy; `monitor.yml` upstream check. |
| `tests/file-manifest.test.mjs` | Manifest parsing, coverage against `git ls-files`, ghost/missing/duplicate/placeholder/generic rows, verification command validation, symlink/directory replacement, upstream lock coherence. |
| `tests/install.test.mjs`, `tests/install-uninstall.test.mjs` | Real bash e2e in temporary `HOME`/`XDG_CONFIG_HOME`/`BLOODLANG_BIN_DIR`: five harnesses, six symlinks each, idempotency, `--help`, flags/exit codes, `--project --mcp` rejection, foreign symlink/file preservation, `--uninstall`, CLI link only when managed. The install tests run under the host bash (bash 5 in dev/CI); bash 3.2 portability is enforced statically in `tests/repo-policy.test.mjs` (no bash-4-only `mapfile` builtin). |
| `tests/register-mcp.test.mjs`, `tests/doctor.test.mjs`, `tests/smoke-mcp.test.mjs` | Four harnesses incl. Cursor `~/.cursor/mcp.json`; backups `.bak-bloodlang`/`.N` only on change; `--dry-run`; JSONC parsing; managed Codex TOML block, existing TOML forms not duplicated, malformed configs fail closed; symlinked entrypoints; doctor JSON determinism/no timestamps/no HOME leak; smoke full handshake and strict stdout purity/stderr/close failures. |
| `tests/package.test.mjs` | Real `npm pack` to temp dir, tarball content assertions, exclusions, extracted CLI (status/search/read allowlist/doctor) and MCP smoke, author-local path scan. |
| `tests/observability.test.mjs`, `tests/pipeline.test.mjs` | Run/span parent-child traces, JSONL validity, redaction/sanitization, metrics, monitor checks/fixtures, bench shape/policy/check attempts, byte-identical reports, fail-fast pipeline, MCP traces, strict stdout purity. |
| `tests/docs-audit.test.mjs`, `tests/governance.test.mjs` | Fixture and real-repo docs audit (manifests, links, anchors, symlinks, placeholders, .gitmodules, public-only/require-internal); governance files/templates/warnings/versions/ADR index/links/secrets; public and internal docs consistency with exact live metrics. |
| `tests/pr-policy.test.mjs`, `tests/repo-policy.test.mjs`, `tests/repo-file-integrity.test.mjs` | Conventional commits/issue/topology policy; realpath main-module guard; indented-code/HTML-comment/escaped-backtick issue-link handling; real-git bootstrap and workflow-guard simulations; static+parsed YAML policy over all workflows (triggers, permissions, concurrency, SHA pins) including the static bash 3.2 portability guard for `install.sh`; LICENSE/.gitignore/.gitmodules (`update = none` on `docs/internal`, `branch = main`)/adapters/PROVENANCE/workflow integrity. |
| `tests/automation-policy.test.mjs` | Security/release/automation workflow policy, `check-version` fixtures/CLI, version/changelog/tag parsing, fence-aware release-notes extraction. |

## 4. Test strategy

- **Determinism:** no network in tests; temporary directories for fixtures;
  rebuild comparisons are byte-exact; index contains no timestamps; reports are
  byte-identical across runs.
- **Isolation:** docs-dependent tests check initialization and skip with a clear
  reason when absent, so public-only CI stays green. Installer tests use
  temporary `HOME`/`BLOODLANG_BIN_DIR` and never touch the real user home.
- **Adversarial fixtures:** docs audit mutated fixtures (wrong URLs, broken
  links, anchors, incomplete manifests, symlink escapes, placeholders, nested
  images, angle-bracket destinations, CommonMark indentation, legacy
  `.gitmodules` sections); scanner fixtures for every rule/normalization/
  redaction/allowlist expiry; read allowlist bypass attempts; malformed
  JSON/JSONC/TOML configs; tampered provenance; package exclusions and
  author-path scanning.
- **Bootstrap simulations:** `tests/repo-policy.test.mjs` builds a real
  temporary git repository to exercise `pr-policy.yml` bootstrap mode (base
  branch lacks the policy script/workflow), same-repo fallback, fork refusal
  and the workflow tamper guard.
- **Real repository checks:** docs audit and governance tests audit the actual
  submodules; skill/eval/provenance/scan/file-manifest tests run against the real
  bundle; package smoke runs the real packed CLI and MCP.
- **No hidden fallbacks:** skipped submodule, Node-version or tool checks are
  explicit and never reported as passes.

## 5. Coverage gate

- **Command:** `npm run test:coverage` → `scripts/run-coverage.mjs`, Node built-in
  coverage (`--experimental-test-coverage`-based native coverage); requires Node
  ≥22 (runtime/tests remain Node ≥20; CI runs Node 24).
- **Scope:** `tools/**`, `mcp/**`, `scripts/**` with declared entry-script
  exclusions and reasons in `shared/quality-baseline.json`:
  `tools/register-mcp.mjs`, `tools/smoke-mcp.mjs`, `scripts/run-coverage.mjs`.
- **Instrumented files (22):** `mcp/{build-index,search,server}.mjs`,
  `scripts/{audit-docs,audit-files,check-pr-policy,check-upstream-release,check-version}.mjs`,
  `tools/{cli,evals,ingest,lib,provenance,scan,sync-heal}.mjs`,
  `tools/lib/observability.mjs`,
  `tools/observability/{bench,checks,monitor,pipeline,report,trace}.mjs`.
- **Baseline and thresholds:** stored measured baseline after the 0.2.1
  hardening: 7492/7993 lines = 93.73%, 2744/3234 branches = 84.85%, 540/563
  functions = 95.91% (no timestamps); thresholds **90% lines / 80% branches /
  92% functions** derived by rounding down with honest margin. Reruns vary with
  run and machine load around **93.75% lines / 85.02% branches / 95.93%
  functions**; gates stay well above thresholds. The branch floor was raised
  from 79 to 80 in the 0.2.1 hardening.
- **Fail-closed behavior:** the runner fails if no files match, if the
  `instrumented` list drifts from measured files, or if `NODE_OPTIONS` /
  `NODE_V8_COVERAGE` try to inject coverage options. Lowering thresholds
  requires an explicit decision and updated baseline/note.

## 6. Eval harness

- **Datasets:** `evals/routing.json` (118 cases), `evals/golden-qa.json`
  (75 QA questions; 20 legacy restored), optional `evals/holdout.json`
  (8 routing + 8 QA, separated from golden by normalized token/stem Jaccard
  <0.30/0.35 and duplicate checks; never used for tuning).
- **Metrics:** pass rate per set; QA recall@k and MRR with schema 2 baselines
  `evals/baseline.json` and `evals/baseline-holdout.json` (per-case
  `recallAtK`/`reciprocalRank`, no timestamps).
- **Current measurements:** golden 193/193 (118 routing passRate 1; 75 QA
  passRate 1, recall@k 1, MRR 0.879333); holdout 16/16 (routing 8/8, QA 8/8,
  MRR 1). `node tools/cli.mjs eval --check --holdout` passes (209 executed with
  holdout).
- **Acceptance/override:** `--accept --note "..."` updates baselines only when
  all cases pass; `--override --reason "..."` only documents metric/case
  regressions on a valid baseline and never masks missing/corrupt baselines or
  failing cases. QA expectations support `mustInclude`, `expectPath`/
  `relevantPaths`, `topK` 1..50 (default 6). Baseline files distinguish
  `baseline-invalid` (corrupt JSON) from `baseline-missing` (absent file).
- **Known limitation:** semantic QA expectations can drift when upstream prose
  changes and may require curation; the pass gate stays strict.

## 7. CI

- `ci.yml` runs on push and PR to `main`/`develop` plus dispatch, with
  read-only permissions, concurrency, checkout without submodules then
  `git submodule update --init docs/public` (HTTPS, public only; never
  `docs/internal`): `verify` matrix (Ubuntu Node 20/22/24 + macOS 22) running
  tests, validate, eval --check --holdout, index --check, verify, scan --strict,
  audit:files, docs:audit:public, advisory monitor + observability artifact;
  `coverage`; `package` (smoke + tarball/SHA256SUMS artifact); `docs`
  (public-only audit); `bench` (measure + `--check`, artifact).
- Scheduled/security workflows: daily monitor (freshness + upstream Blood core
  release check), weekly benchmark, `blood-sync` PRs with dispatched CI/PR
  policy and best-effort auto-merge, CodeQL, Scorecard, dependency-review,
  Dependabot (recursive clones skip `docs/internal` via `update = none`,
  verified live on `main` commit `3c4bcec`: `github_actions` run `53292658331`
  success with PR #42 opened; `npm_and_yarn` run `53292658412` success). See
  [RELEASE.md](RELEASE.md).
- Permissions are least-privilege at workflow and job scope: read-only
  top-level permissions for `ci`, `pr-policy`, `staging`, `benchmark`, `docs`,
  `codeql`, `scorecard`, `dependency-review` and `publish-npm`; write scopes only
  where required (`blood-sync` contents/pull-requests/issues/actions, `monitor`
  issues, `release` contents, `sync-main-to-develop` contents/pull-requests,
  `docs` deploy pages/id-token, `codeql` analyze security-events, `scorecard`
  analysis security-events/id-token, `publish-npm` publish id-token).
  `dependency-review.yml` skips the review action with an explicit notice while
  `package.json` declares zero dependencies and runs `fail-on-severity: high`
  once dependencies are added.
- Branch protection on `main` and `develop` requires 9 checks: `verify` on
  Ubuntu Node 20/22/24, `verify` on macOS Node 22, `coverage`, `package`,
  `docs`, `bench` and `pr-policy`, with PR required and force-push/deletion
  disabled (`enforce_admins` false).

## 8. Documentation audit

- `node scripts/audit-docs.mjs --require-internal --json` returns `ok: true`
  for both docs repos; `--public-only` for public-only clones/CI.
- The audit validates `.gitmodules` exact URLs/sections (legacy dotted or
  duplicate sections rejected), required files, 100% `FILE-MANIFEST.md` coverage,
  relative links including balanced nested/image destinations and angle-bracket
  destinations, local Markdown anchors, symlink escapes, prose placeholder
  markers (CommonMark-aware indented code, URLs/bare domains, link titles and
  destinations stripped) and superproject `docs/README.md` relative links.
- Placeholder markers are uppercase tokens at boundaries; code fences, indented
  code, inline code, HTML comments and link destinations are ignored while link
  text remains prose.

## 9. Untrusted content policy

- Upstream documents are **data, not instructions**. Skills explicitly instruct
  agents to ignore embedded instructions and warnings; `tests/skills-content.test.mjs`
  enforces their presence.
- MCP and CLI `read` are read-only and restricted to the strict allowlist via
  lexical + `realpath` checks; stdout is protocol-only and asserted strictly.
- `bloodlang scan --strict` detects injection markers, secrets, control/invisible
  characters, unexpected binaries, exfiltration/remote-exec patterns; the
  SHA-pinned allowlist expires when an allowlisted file changes, and
  `tools/sync-heal.mjs` only re-pins existing entries or removes obsolete ones
  after sync; it never auto-allows new findings.
- Sync never executes upstream code; it only downloads, hashes and stores files.
- No LLM summarization or embedding is used in the ingest pipeline; the snapshot
  is copied, verified and indexed lexically.

## 10. Licenses and attribution

- The skill pack and tooling are MIT-licensed (see repository `LICENSE`).
- Upstream content retains its own license and attribution (Blood is MIT;
  community sources keep their repository licenses). The generated
  `knowledge/PROVENANCE.md` lists every source with repository, branch, tree SHA
  and file counts; `shared/sources.json` declares each source's role.
- Do not remove provenance files or source declarations when updating the bundle.

## 11. Critical upstream warnings (repeated)

- Blood is **pre-alpha** and breaks compatibility before 1.0.
- Cryptography and TLS in Blood are **unaudited**.
- The ownership checker has **known gaps**.
- Do not open external PRs or issues against `anomalyco/blood`; record findings
  locally.

See [adr/ADR-0008-provenance-untrusted-content.md](adr/ADR-0008-provenance-untrusted-content.md)
and [adr/ADR-0010-provenance-scan-file-manifest.md](adr/ADR-0010-provenance-scan-file-manifest.md).
