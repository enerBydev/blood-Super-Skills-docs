# Offline / air-gapped installation

The skill is designed to run fully offline once the folder or tarball is copied.

## 1. On a connected machine

```bash
git clone --recurse-submodules https://github.com/enerBydev/blood-Super-Skills.git blood-super-skill
cd blood-super-skill
# A plain clone can initialize public docs explicitly instead:
# git submodule update --init docs/public
npm test                                  # optional: verify (no network used)
cd ..
tar --exclude='blood-super-skill/docs/internal' -czf blood-super-skill.tar.gz blood-super-skill
```

Recursive clones skip the optional private documentation submodule by default
(`update = none` in the main repository's `.gitmodules`), so no private
credentials are required and the checkout stays clean. With SSH configured,
initialize it explicitly with
`git -c submodule.docs/internal.update=checkout submodule update --init docs/internal`.

The repository ships the complete `knowledge/` bundle (Blood `v0.0.30`,
525 files, 4,864,726 bytes, 12 releases, 44 advisories, 18 guide cards) and
`knowledge/search-index.json` (514 documents, 2636 sections, 32,001 terms);
there are **no npm dependencies**, so no `npm install` is required.
Alternatively build the npm tarball with `npm pack` (it includes `docs/public`
when initialized and never `docs/internal`, tests or evals).

## 2. Transfer and install on the offline machine

Requirements: Node.js ≥20 (`node --version`) and bash. Copy the tarball, extract, then:

```bash
tar -xzf blood-super-skill.tar.gz
cd blood-super-skill
./install.sh --harness opencode,claude,codex,cursor,generic
# or project-local (Cursor rule included):
./install.sh --project --harness opencode,claude,cursor
# register MCP configs in HOME (opencode, codex, claude, cursor):
./install.sh --mcp
# check the bundle:
./install.sh --check
```

The installer only creates symlinks and one CLI symlink in `~/.local/bin`
(or `$BLOODLANG_BIN_DIR`). It respects `HOME`, `XDG_CONFIG_HOME` and
`BLOODLANG_BIN_DIR`, never overwrites existing non-symlink files or foreign
symlinks without `--force`, and supports `--uninstall` to remove only managed
links. If symlinks are not usable (some Windows setups), copy the
`skills/bloodlang*` folders into the harness skills directory and invoke the
CLI/MCP with `node` using absolute paths.

## 3. MCP without the installer

Register the server directly (all paths absolute) or run
`node tools/register-mcp.mjs opencode codex claude cursor --dry-run` to preview:

- Claude Code / Cursor (`~/.claude.json` / `~/.cursor/mcp.json`):
  `{ "mcpServers": { "bloodlang": { "command": "node", "args": ["/opt/blood-super-skill/mcp/server.mjs"] } } }`
- OpenCode uses the `mcp.servers.bloodlang` shape from `adapters/opencode-mcp.json`.
- Codex uses the managed TOML block from `adapters/codex-config.toml.snippet`.
- Generic clients connect any stdio MCP client to `node <root>/mcp/server.mjs`.

`tools/register-mcp.mjs` validates existing configs before writing, supports
simple JSONC for OpenCode, creates `.bak-bloodlang*` backups only when an
existing file changes, and fails closed on malformed JSON/JSONC/TOML configs
(Codex TOML validation is a conservative subset of TOML 1.0).

## 4. What works offline

- All `bloodlang` CLI commands except `sync`: `status`, `search`, `guide`,
  `read`, `route`, `index`, `validate`, `verify`, `scan`, `eval`,
  `monitor`, `bench`, `trace`, `report`, `pipeline`, `doctor`, `mcp`, `help`.
- All MCP tools (`search`, `read`, `guide`, `route`, `status`).
- Agent Skills discovery and progressive disclosure.
- Verification gates: `validate`, `verify`, `scan --strict`, `audit:files`,
  `eval --check --holdout`, `docs:audit:public`, `npm test`, `npm run test:coverage`
  (Node ≥22), `npm run package:smoke` (needs local `npm`/`tar`, no network).
- `node tools/sync-heal.mjs --dry-run --json` inspects allowlist healing offline
  (sync itself requires network).

What does **not** work without network: `sync` (upstream refresh), installing the
Blood compiler itself, and any Blood package download (`blood pkg add`). The Blood
toolchain is a separate install — see `knowledge/upstream/blood-core/README.md`.
GitHub Pages/CI workflows are optional online automation, not needed for local use.

## 5. Verify

```bash
bloodlang status
bloodlang doctor --json
bloodlang validate
bloodlang verify
bloodlang scan --strict
bloodlang eval --check --holdout
bloodlang guide list
bloodlang monitor --json
bloodlang pipeline --json
node tools/sync-heal.mjs --dry-run --json
printf '%s\\n' '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}' | node mcp/server.mjs
```

See [HARNESSES.md](../HARNESSES.md) and [TESTING.md](../TESTING.md).
