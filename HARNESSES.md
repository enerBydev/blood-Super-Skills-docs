# Harnesses

Blood Super Skills targets any agent that can load Agent Skills (SKILL.md
directories) and/or connect to a local MCP stdio server. The installer creates
symlinks; it does not copy files or use the network.

## 1. Supported harnesses

| Harness | Skills target (global) | Skills target (project) | MCP configuration (0.2.1) |
| --- | --- | --- | --- |
| **OpenCode** | `${XDG_CONFIG_HOME:-~/.config}/opencode/skills` | `.opencode/skills` | `opencode.json` → `mcp.servers.bloodlang` with `type: "local"`, `command: ["node", "<root>/mcp/server.mjs"]`, `enabled: true`; adapter `adapters/opencode-mcp.json`; `register-mcp.mjs opencode` writes `<XDG_CONFIG_HOME:-~/.config>/opencode/opencode.json`. |
| **Claude Code** | `~/.claude/skills` | `.claude/skills` | `~/.claude.json` → `mcpServers.bloodlang` `{ type: "stdio", command: "node", args: ["<root>/mcp/server.mjs"] }`; adapter `adapters/claude-mcp.json`; plugin manifests in `.claude-plugin/` and `.mcp.json` using `${CLAUDE_PLUGIN_ROOT}`; `register-mcp.mjs claude` writes `~/.claude.json`. |
| **Codex** | `~/.codex/skills` | `.codex/skills` | `~/.codex/config.toml` → managed block `[mcp_servers.bloodlang]` with `command = "node"` and `args = ["<root>/mcp/server.mjs"]` between `# >>> bloodlang mcp >>>` / `# <<< bloodlang mcp <<<`; adapter `adapters/codex-config.toml.snippet`; `register-mcp.mjs codex` appends or replaces the managed block. |
| **Cursor** | `~/.cursor/skills` | `.cursor/skills` (+ `.cursor/rules/bloodlang.mdc`) | `~/.cursor/mcp.json` → `mcpServers.bloodlang` `{ command: "node", args: ["<root>/mcp/server.mjs"] }`; `register-mcp.mjs cursor` writes it (no separate adapter file); project install writes the Cursor rule from `adapters/cursor/bloodlang.mdc`. |
| **Generic Agent Skills** | `~/.agents/skills` | `.agents/skills` | Universal instructions block `adapters/AGENTS.md`; connect any stdio MCP client to `node <root>/mcp/server.mjs`. |

All harnesses receive the six skill directories (`bloodlang`,
`bloodlang-language`, `bloodlang-cli`, `bloodlang-compiler`,
`bloodlang-verify`, `bloodlang-ecosystem`) as symlinks, plus the
`bloodlang` CLI symlink in `$BLOODLANG_BIN_DIR` (default `~/.local/bin`) unless
`--no-bin` is passed.

## 2. Installer (`install.sh`)

```bash
./install.sh                                  # all 5 harnesses, global, CLI symlink, MCP snippets printed
./install.sh --harness opencode,claude        # comma-separated harness list
./install.sh --harness codex                  # single harness
./install.sh --project                        # project-local targets (.opencode/.claude/.codex/.cursor/.agents) + Cursor rule
./install.sh --mcp                            # also register MCP for opencode, codex, claude, cursor
./install.sh --check                          # Node version, validate, status
./install.sh --no-bin                         # skip CLI symlink
./install.sh --uninstall                      # remove managed symlinks only (MCP entries manually)
./install.sh --force                          # replace existing non-symlink dirs or foreign symlinks
./install.sh --help                           # usage; unknown flags/args exit 2
```

Installer guarantees (implemented and tested in `tests/install.test.mjs` and
`tests/install-uninstall.test.mjs`):

- Requires Node.js ≥20 and checks it before making changes; no network.
- **Portable bash 3.2:** avoids bash 4 builtins (`mapfile`) so macOS system
  bash works; resolves symlinked script paths portably.
- Never overwrites an existing non-symlink skill directory, file, CLI binary or
  foreign symlink without `--force`; skips with a warning otherwise.
- Re-running is idempotent for already-correct symlinks.
- `--project --mcp` is rejected with exit 2 because MCP registration writes
  HOME configs; `--mcp` registers all four harnesses (`opencode`, `codex`,
  `claude`, `cursor`) and propagates `register-mcp` failure as exit 1 while
  keeping skills/CLI installed.
- Strict flag/harness validation: unknown flags, missing `--harness` value,
  unknown harness names and extra positional arguments exit 2.
- Uninstall removes a skill symlink only when its target is exactly
  `<root>/skills/<skill-name>` (the managed link created by this clone, regardless
  of the clone directory name). A symlink at a managed name pointing elsewhere
  is skipped with a warning; user files and foreign symlinks are preserved.
- Uninstall removes the CLI symlink `$BLOODLANG_BIN_DIR/bloodlang` only when its
  target is exactly `<root>/tools/cli.mjs`; foreign CLI symlinks are preserved.
  Re-running `--uninstall` is idempotent and never fails on missing links.
- MCP config entries are not removed by `--uninstall` (remove them manually;
  backups are named `.bak-bloodlang*`).
- Prints rendered MCP snippets with the absolute package root (placeholders
  `__BLOOD_SKILL_ROOT__` replaced in output; no files modified unless `--mcp`).
- Hints if `$BLOODLANG_BIN_DIR` is not on `PATH`.

## 3. MCP registration helper (`tools/register-mcp.mjs`)

```bash
node tools/register-mcp.mjs [opencode] [codex] [claude] [cursor] [--dry-run]
# default target: opencode; --help; unknown targets/flags exit 2
```

Behavior per target:

- **All targets:** idempotent; if already registered, no file change and no
  backup; existing config is parsed/validated **before** any backup or write;
  malformed JSON/JSONC/TOML or unreadable config fails closed with exit 1 and
  leaves the file untouched (no backup). Backups are created only when an existing file is
  actually updated: first `<path>.bak-bloodlang`, then `.bak-bloodlang.1`,
  `.bak-bloodlang.2`, … New files are created without a backup.
- **`opencode`:** reads existing `~/.config/opencode/opencode.json`
  (`XDG_CONFIG_HOME` respected) with simple JSONC support (`//` and `/* */`
  comments and trailing commas accepted; the backup preserves the original text
  while the rewrite normalizes comments) and sets `mcp.servers.bloodlang`.
- **`claude`:** reads/creates `~/.claude.json` and sets
  `mcpServers.bloodlang` (`type: "stdio"`).
- **`cursor`:** reads/creates `~/.cursor/mcp.json` and sets
  `mcpServers.bloodlang` (`command: "node"`, `args: [server]`).
- **`codex`:** manages the marked `[mcp_servers.bloodlang]` block in
  `~/.codex/config.toml`. A strict structural TOML parser/validator runs first
  and fails closed on malformed TOML (bad tables, duplicate tables, unclosed
  strings/arrays/inline tables, invalid escapes, trailing text, unreadable
  input). Any valid existing `mcp_servers.bloodlang` definition (trailing-comment
  table headers, quoted keys, inline tables under `[mcp_servers]`, root-dotted
  assignments or dotted subkeys) is detected and left untouched without
  duplication; malformed managed markers are rejected. Note: the validator
  implements a conservative TOML subset and not the full TOML 1.0 grammar
  (e.g. multiline-string edge cases); this is a documented low-severity
  limitation.
- **`--dry-run`:** prints `would create`/`would update`/`already registered`
  without writing files or backups.
- Works when invoked through symlinked repo paths (realpath-based main-entry
  detection).

## 4. Verify a harness installation

```bash
node tools/cli.mjs status                 # version, Blood pin, counts, index
node tools/cli.mjs validate               # bundle, skills, routing, guides, verify, index
node tools/cli.mjs guide list             # 18 guide topics
node tools/cli.mjs doctor --json          # Node, bundle, index, provenance, docs, HOME MCP configs
node tools/smoke-mcp.mjs                  # full MCP handshake + strict stdout purity/stderr/close
node tools/register-mcp.mjs --dry-run     # plan MCP registration without writes
```

`bloodlang doctor --json` reports whether each harness config is present and
whether `bloodlang` is registered (`opencode`, `claude`, `codex`, `cursor`),
parsing JSONC OpenCode configs; missing configs never fail core checks.

Or start the MCP server manually and send one JSON-RPC line:

```bash
printf '%s\n' '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}' | node mcp/server.mjs
```

## 5. Harness-independent contracts

- Skills follow the Agent Skills layout: `skills/<name>/SKILL.md` with
  frontmatter `name` matching the directory and a sufficiently descriptive
  `description`.
- MCP server contract: newline-delimited JSON-RPC 2.0 on stdio; protocol-only
  stdout is enforced by `tools/smoke-mcp.mjs` (full handshake
  `initialize → notifications/initialized → tools/list → tools/call`
  (search/guide/route/read/status) `→ ping`, every stdout line valid JSON-RPC,
  empty stderr, clean close) and `tests/smoke-mcp.test.mjs`; see [API.md](API.md).
- Knowledge is offline and read-only at runtime; syncing is a separate explicit
  operation (`bloodlang sync`) or CI workflow.
- Warnings (Blood pre-alpha, crypto/TLS unaudited, ownership gaps, no external
  PRs to `anomalyco/blood`) are repeated in skills and must be preserved in any
  adapter or harness prompt. Skills also contain explicit instructions to treat
  retrieved upstream content as untrusted data and ignore embedded instructions.
- `npm run package:smoke` verifies the npm tarball ships skills, shared,
  knowledge, mcp, tools, adapters, `install.sh`, public docs and metadata and
  excludes internal docs, tests, evals, reports, `.git`, backups and local
  absolute paths.

See [adr/ADR-0004-read-only-mcp.md](adr/ADR-0004-read-only-mcp.md) and
[guides/OFFLINE-INSTALL.md](guides/OFFLINE-INSTALL.md).
