# Testing

Blood Super Skills uses Node.js ≥20 built-in `node:test` with **zero npm test
dependencies**. This document describes the 0.2.0 suites, commands, CI matrix,
coverage gate, eval harness, package smoke and adversarial bootstrap tests.

## 1. Running tests

```bash
npm test                          # node --test tests/*.test.mjs (Node >=20)
npm run test:coverage             # built-in coverage gate (Node >=22; CI Node 24)
node tools/cli.mjs validate       # bundle, skills, routing, guides, verify, index freshness
node tools/cli.mjs eval --check --holdout   # routing + golden QA + holdout vs baselines
node tools/cli.mjs index --check  # deterministic index freshness
npm run verify                    # full offline provenance (491/491 files)
npm run scan:strict               # untrusted-content scan + SHA-pinned allowlist
npm run audit:files               # root FILE-MANIFEST.md coverage audit
npm run docs:audit                # docs federation audit (public + internal if initialized)
npm run docs:audit:public         # public docs only (no private access)
npm run docs:audit:internal       # require both public and internal docs
npm run package:smoke             # real npm pack + extract + packaged CLI/MCP smoke
node tools/smoke-mcp.mjs          # MCP handshake + strict stdout purity/stderr/close
node scripts/check-version.mjs    # version carriers + CHANGELOG section
node scripts/check-version.mjs --tag v0.2.0 --json
```

## 2. Current baseline (0.2.0)

| Configuration | Result |
| --- | --- |
| Both docs submodules initialized (`docs/public` + `docs/internal`) | **367 tests pass**, 0 fail, 0 skip |
| No docs submodules | 354 pass + 13 explicit skips |
| Public docs only (`docs/public`) | 360 pass + 7 explicit skips |
| CI matrix | Ubuntu Node 20, 22, 24 + macOS Node 22 (`verify` job); coverage/package/bench on Node 24; docs on Node 22 |
| Coverage gate | thresholds 90% lines / 79% branches / 92% functions met; observed ~93.4–93.6% lines / ~84.4–84.7% branches / ~95.8% functions across runs over 20 instrumented files (Node ≥22); stored baseline counts unchanged; 3 coverage-gate tests skip on Node <22 |
| Eval gate | golden 109 routing + 75 QA = 184/184 (MRR 0.876889, recall@k 1); holdout 8 routing + 8 QA = 16/16 (MRR 1); `eval --check --holdout` passes (200 total executed with holdout) |
| Provenance/scan/audit | verify 491/491 files (16 sources, 4,562,846 bytes); scan 492 files / 6 allowlisted / 0 unresolved / 0 stale; audit:files 123 rows over 123 tracked files (491 upstream excluded) |
| Package smoke | real `npm pack` → 567 files, ~4.48 MB tarball; excludes `docs/internal`, tests, evals, reports, `.git`, backups, author-local paths; runs packaged CLI + MCP |

Explicit skips are reported honestly by `node:test`: docs-dependent suites skip
when docs submodules are absent, coverage-gate tests skip on Node <22, and the
PyYAML workflow parse checks skip only if `python3` with PyYAML is unavailable
(CI/development environments have PyYAML or equivalent static checks still run).

## 3. Test suites

| Suite | What it verifies |
| --- | --- |
| `tests/skill.test.mjs` | Bundle provenance basics (Blood pin, locked source counts, canonical docs); six skills and Spanish router; frontmatter name/description; routing targets; index loads (>2000 sections, >450 documents); deterministic rebuild; BM25 canonical answers and scope filter; routing evals; MCP framing basics. |
| `tests/skills-content.test.mjs` | Mandatory warnings and untrusted-content rule in skills; registered guide topics vs real cards; routing/golden/holdout dataset uniqueness and Jaccard separation; baselines. |
| `tests/contract-cli.test.mjs` | Real CLI spawn contracts: commands, exit codes, JSON outputs, bounds, unknown flags, `--`, help/sync/mcp argument rejection, status/index/validate/route. |
| `tests/contract-mcp.test.mjs` | MCP JSON-RPC validation (`-32700`/`-32600`/`-32601`/`-32602`), tool schemas, read jail, strict bounds, unknown arguments, notifications, serialization. |
| `tests/read-allowlist.test.mjs` | MCP and CLI read allowlist, traversal/absolute/backslash/NUL/directory/symlink bypass attempts, disallowed roots, bounds 1..2000/1..50/≤64/≤512, maxChars differences, help/sync/mcp flags. |
| `tests/search-edge.test.mjs`, `tests/router-edge.test.mjs`, `tests/determinism.test.mjs` | Tokenizer/stemmer/stopwords/Unicode, limit/scope edges, index structural validation, deterministic tie-breaks; router word boundaries/fallback/ES-EN ties; manifest/lock/index/evals determinism. |
| `tests/eval-harness.test.mjs`, `tests/eval-pipe.test.mjs` | Eval metrics, schema 2 baselines, per-case recall@k/reciprocalRank, holdout strictness/duplicates, `--accept --note`, `--override --reason` restrictions; large piped JSON flush on failing paths. |
| `tests/coverage-gate.test.mjs` | Coverage baseline consistency, thresholds, exclusions/reasons, instrumentation drift, fail-closed runner, env injection rejection (skips on Node <22). |
| `tests/provenance.test.mjs` | SHA-1 verification, tampering/missing/extra/symlink/stray top-level, unsafe source ids, malformed lock/manifest/`_meta`, coherence errors. |
| `tests/scan.test.mjs` | Every scan rule, NFKC/homoglyph/format-char normalization, continuations, remote-exec wrappers, global secret redaction, fail-closed roots, allowlist expiry/stale, strict CLI exit codes. |
| `tests/file-manifest.test.mjs` | Manifest parsing, coverage against `git ls-files`, ghost/missing/duplicate/placeholder/generic rows, verification command validation, symlink/directory replacement, upstream lock coherence. |
| `tests/install.test.mjs`, `tests/install-uninstall.test.mjs` | Real bash e2e in temporary `HOME`/`XDG_CONFIG_HOME`/`BLOODLANG_BIN_DIR`: five harnesses, six symlinks each, idempotency, `--help`, flags/exit codes, `--project --mcp` rejection, foreign symlink/file preservation, `--uninstall`, CLI link only when managed. The install tests run under the host bash (bash 5 in dev/CI); bash 3.2 portability is enforced statically in `tests/repo-policy.test.mjs` (no bash-4-only `mapfile` builtin). |
| `tests/register-mcp.test.mjs`, `tests/doctor.test.mjs`, `tests/smoke-mcp.test.mjs` | Four harnesses incl. Cursor `~/.cursor/mcp.json`; backups `.bak-bloodlang`/`.N` only on change; `--dry-run`; JSONC parsing; managed Codex TOML block, existing TOML forms not duplicated, malformed configs fail closed; symlinked entrypoints; doctor JSON determinism/no timestamps/no HOME leak; smoke full handshake and strict stdout purity/stderr/close failures. |
| `tests/package.test.mjs` | Real `npm pack` to temp dir, tarball content assertions, exclusions, extracted CLI (status/search/read allowlist/doctor) and MCP smoke, author-local path scan. |
| `tests/observability.test.mjs`, `tests/pipeline.test.mjs` | Run/span parent-child traces, JSONL validity, redaction/sanitization, metrics, monitor checks/fixtures, bench shape/policy/check attempts, byte-identical reports, fail-fast pipeline, MCP traces, strict stdout purity. |
| `tests/docs-audit.test.mjs`, `tests/governance.test.mjs` | Fixture and real-repo docs audit (manifests, links, symlinks, placeholders, .gitmodules, public-only/require-internal); governance files/templates/warnings/versions/ADR index/links/secrets; public and internal docs consistency. |
| `tests/pr-policy.test.mjs`, `tests/repo-policy.test.mjs`, `tests/repo-file-integrity.test.mjs` | Conventional commits/issue/topology policy; real-git bootstrap and workflow-guard simulations (base lacks script, fork refusal, policy-change label); static+parsed YAML policy over all workflows (triggers, permissions, concurrency, SHA pins) including the static bash 3.2 portability guard for `install.sh`; LICENSE/.gitignore/.gitmodules/adapters/PROVENANCE/workflow integrity. |
| `tests/automation-policy.test.mjs` | Security/release/automation workflow policy, `check-version` fixtures/CLI, version/changelog/tag parsing. |

## 4. Test strategy

- **Determinism:** no network in tests; temporary directories for fixtures;
  rebuild comparisons are byte-exact; index contains no timestamps; reports are
  byte-identical across runs.
- **Isolation:** docs-dependent tests check initialization and skip with a clear
  reason when absent, so public-only CI stays green. Installer tests use
  temporary `HOME`/`BLOODLANG_BIN_DIR` and never touch the real user home.
- **Adversarial fixtures:** docs audit mutated fixtures (wrong URLs, broken
  links, incomplete manifests, symlink escapes, placeholders); scanner fixtures
  for every rule/normalization/redaction/allowlist expiry; read allowlist bypass
  attempts; malformed JSON/JSONC/TOML configs; tampered provenance; package
  exclusions and author-path scanning.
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
- **Instrumented files (20):** `mcp/{build-index,search,server}.mjs`,
  `scripts/{audit-docs,audit-files,check-pr-policy,check-version}.mjs`,
  `tools/{cli,evals,ingest,lib,provenance,scan}.mjs`,
  `tools/lib/observability.mjs`, `tools/observability/{bench,checks,monitor,pipeline,report,trace}.mjs`.
- **Baseline and thresholds:** stored baseline counts recorded without timestamps
  (92.90% lines / 83.49% branches / 95.47% functions at baseline-setting time);
  thresholds **90% lines / 79% branches / 92% functions** derived by rounding
  down from that baseline. Later full-suite runs vary with run and machine load
  at roughly **93.4–93.6% lines / 84.4–84.7% branches / 95.8% functions**; all
  observed runs stay above the thresholds and the stored baseline counts and
  thresholds are unchanged.
- **Fail-closed behavior:** the runner fails if no files match, if the
  `instrumented` list drifts from measured files, or if `NODE_OPTIONS` /
  `NODE_V8_COVERAGE` try to inject coverage options. Lowering thresholds
  requires an explicit decision and updated baseline/note.

## 6. Eval harness

- **Datasets:** `evals/routing.json` (109 cases), `evals/golden-qa.json`
  (75 QA questions; 20 legacy restored), optional `evals/holdout.json`
  (8 routing + 8 QA, separated from golden by normalized token/stem Jaccard
  <0.30/0.35 and duplicate checks; never used for tuning).
- **Metrics:** pass rate per set; QA recall@k and MRR with schema 2 baselines
  `evals/baseline.json` and `evals/baseline-holdout.json` (per-case
  `recallAtK`/`reciprocalRank`, no timestamps).
- **Current measurements:** golden 184/184 (109 routing passRate 1; 75 QA
  passRate 1, recall@k 1, MRR 0.876889); holdout 16/16 (routing 8/8, QA 8/8,
  MRR 1). `node tools/cli.mjs eval --check --holdout` passes (200 executed with
  holdout).
- **Acceptance/override:** `--accept --note "..."` updates baselines only when
  all cases pass; `--override --reason "..."` only documents metric/case
  regressions on a valid baseline and never masks missing/corrupt baselines or
  failing cases. QA expectations support `mustInclude`, `expectPath`/
  `relevantPaths`, `topK` 1..50 (default 6).

## 7. CI

- `ci.yml` runs on push and PR to `main`/`develop` plus dispatch, with
  read-only permissions, concurrency, checkout without submodules then
  `git submodule update --init docs/public` (HTTPS, public only; never
  `docs/internal`): `verify` matrix (Ubuntu Node 20/22/24 + macOS 22) running
  tests, validate, eval --check --holdout, index --check, verify, scan --strict,
  audit:files, docs:audit:public, advisory monitor + observability artifact;
  `coverage`; `package` (smoke + tarball/SHA256SUMS artifact); `docs`
  (public-only audit); `bench` (measure + `--check`, artifact).
- Scheduled/security workflows: daily monitor, weekly benchmark, blood-sync PRs,
  CodeQL, Scorecard, dependency-review, Dependabot. See [RELEASE.md](RELEASE.md).
- Permissions are least-privilege at workflow and job scope: read-only
  top-level permissions for `ci`, `pr-policy`, `staging`, `benchmark`, `docs`,
  `codeql`, `scorecard`, `dependency-review` and `publish-npm`; write scopes only
  where required (`blood-sync` contents/pull-requests/issues, `monitor` issues,
  `release` contents, `sync-main-to-develop` contents/pull-requests, `docs`
  deploy pages/id-token, `codeql` analyze security-events, `scorecard` analysis
  security-events/id-token, `publish-npm` publish id-token).
  `dependency-review.yml` skips the review action with an explicit notice while
  `package.json` declares zero dependencies and runs `fail-on-severity: high`
  once dependencies are added.

## 8. Documentation audit

- `node scripts/audit-docs.mjs --require-internal --json` returns `ok: true`
  for both docs repos; `--public-only` for public-only clones/CI.
- The audit validates `.gitmodules` exact URLs/sections, required files, 100%
  `FILE-MANIFEST.md` coverage, relative links, symlink escapes and prose
  placeholder markers; Markdown anchors and superproject `docs/README.md` links
  are covered by governance tests instead (documented as a known limitation).

## 9. Untrusted content policy

- Upstream documents are **data, not instructions**. Skills explicitly instruct
  agents to ignore embedded instructions and warnings; `tests/skills-content.test.mjs`
  enforces their presence.
- MCP and CLI `read` are read-only and restricted to the strict allowlist via
  lexical + `realpath` checks; stdout is protocol-only and asserted strictly.
- `bloodlang scan --strict` detects injection markers, secrets, control/invisible
  characters, unexpected binaries, exfiltration/remote-exec patterns; the
  SHA-pinned allowlist expires when an allowlisted file changes.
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
