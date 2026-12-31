# Harnesses

Blood Super Skills targets any agent that can load Agent Skills (SKILL.md
directories) and/or connect to a local MCP stdio server. The installer creates
symlinks; it does not copy files or use the network.

## 1. Supported harnesses

| Harness | Skills target (global) | Skills target (project) | MCP configuration |
| --- | --- | --- | --- |
| **OpenCode** | `${XDG_CONFIG_HOME:-~/.config}/opencode/skills` | `.opencode/skills` | `opencode.json` → `mcp.servers.bloodlang` with `type: "local"` and `command: ["node", "<root>/mcp/server.mjs"]`; adapter `adapters/opencode-mcp.json`; `tools/register-mcp.mjs opencode` writes `~/.config/opencode/opencode.json`. |
| **Claude Code** | `~/.claude/skills` | `.claude/skills` | `claude mcp add bloodlang node <root>/mcp/server.mjs` (or `.mcp.json` with `mcpServers`); adapter `adapters/claude-mcp.json`; plugin manifests in `.claude-plugin/` and `.mcp.json` using `${CLAUDE_PLUGIN_ROOT}`; `claude` target in `register-mcp.mjs` uses the CLI when installed, otherwise prints the JSON. |
| **Codex** | `~/.codex/skills` | `.codex/skills` | `~/.codex/config.toml` → `[mcp_servers.bloodlang]` with `command = "node"` and `args = ["<root>/mcp/server.mjs"]`; adapter `adapters/codex-config.toml.snippet`; `register-mcp.mjs codex` appends a marked block if not already present. |
| **Cursor** | `~/.cursor/skills` | `.cursor/skills` | Project scope also writes `.cursor/rules/bloodlang.mdc` from `adapters/cursor/bloodlang.mdc`. MCP registration for Cursor is planned; use the printed stdio server command manually today. |
| **Generic Agent Skills** | `~/.agents/skills` | `.agents/skills` | Universal instructions block `adapters/AGENTS.md`; connect any stdio MCP client to `node <root>/mcp/server.mjs`. |

All harnesses receive the six skill directories (`bloodlang`,
`bloodlang-language`, `bloodlang-cli`, `bloodlang-compiler`,
`bloodlang-verify`, `bloodlang-ecosystem`) as symlinks, plus the
`bloodlang` CLI symlink in `$BLOODLANG_BIN_DIR` (default `~/.local/bin`) unless
`--no-bin` is passed.

## 2. Installer

```bash
./install.sh                                  # all harnesses, global, CLI symlink, MCP snippets printed
./install.sh --harness opencode,claude        # comma-separated harness list
./install.sh --harness codex                  # single harness
./install.sh --project                        # project-local targets and Cursor rule
./install.sh --mcp                            # also run tools/register-mcp.mjs opencode codex claude
./install.sh --check                          # Node version, validate, status
./install.sh --no-bin                         # skip CLI symlink
./install.sh --uninstall                      # remove managed symlinks (MCP entries manually)
./install.sh --force                          # replace existing non-symlink skill dirs
```

Installer guarantees in `0.1.0`:

- Requires Node.js ≥20 and checks it before making changes.
- Never overwrites an existing non-symlink skill directory without `--force`.
- Re-running is idempotent for already-correct symlinks.
- Uninstall only removes symlinks that point into a `blood-super-skill/skills/*`
  path and the CLI symlink.
- Prints rendered MCP snippets with the absolute package root (placeholders
  `__BLOOD_SKILL_ROOT__` are replaced in output; no files are modified for
  MCP unless `--mcp` is passed).
- Hints if `~/.local/bin` is not on `PATH`.

Planned hardening: end-to-end tests in a temporary `HOME`, `--help` coverage,
idempotency guarantees tested in CI, and stricter `register-mcp` behavior
(`cursor` target, JSONC/TOML-safe edits, `.bak-bloodlang*` backups and
`--dry-run`).

## 3. MCP registration helper (`tools/register-mcp.mjs`)

```bash
node tools/register-mcp.mjs [opencode] [codex] [claude]   # default: opencode
```

- `opencode`: edits `~/.config/opencode/opencode.json`, sets
  `mcp.servers.bloodlang`, backs up an existing file to
  `<path>.bak-bloodlang`.
- `codex`: appends a marked `[mcp_servers.bloodlang]` block to
  `~/.codex/config.toml` if not already present, with backup of an existing file.
- `claude`: runs `claude mcp add --scope user bloodlang node <server>` if the
  `claude` CLI is on `PATH`; otherwise prints the `.mcp.json` snippet.
- Unknown targets print a message; current JSON parsing assumes valid JSON for
  OpenCode (backup first; hardened JSONC/TOML handling is planned).

## 4. Verify a harness installation

```bash
node tools/cli.mjs status                 # version, Blood pin, counts, index
node tools/cli.mjs validate               # bundle, skills, routing, guides, index
node tools/cli.mjs guide list             # 17 guide topics
node tools/smoke-mcp.mjs                  # MCP stdio handshake end-to-end
```

Or start the MCP server manually and send one JSON-RPC line:

```bash
printf '%s\n' '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}' | node mcp/server.mjs
```

## 5. Harness-independent contracts

- Skills follow the Agent Skills layout: `skills/<name>/SKILL.md` with
  frontmatter `name` matching the directory and a sufficiently descriptive
  `description`.
- MCP server contract: newline-delimited JSON-RPC 2.0 on stdio, stdout
  protocol-only; see [API.md](API.md).
- Knowledge is offline and read-only at runtime; syncing is a separate explicit
  operation (`bloodlang sync`) or CI workflow.
- Warnings (Blood pre-alpha, crypto/TLS unaudited, ownership gaps, no external
  PRs to `anomalyco/blood`) are repeated in skills and must be preserved in any
  adapter or harness prompt.
