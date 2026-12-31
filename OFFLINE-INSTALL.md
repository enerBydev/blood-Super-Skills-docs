# Offline / air-gapped installation

The skill is designed to run fully offline once the folder is copied.

## 1. On a connected machine

```bash
git clone https://github.com/enerBydev/blood-Super-Skills.git blood-super-skill
cd blood-super-skill
node tools/cli.mjs sync     # optional: refresh the bundle (already committed)
npm test                    # optional: verify
cd ..
tar --exclude='blood-super-skill/node_modules' -czf blood-super-skill.tar.gz blood-super-skill
```

The repository ships the complete `knowledge/` bundle and `knowledge/search-index.json`;
there are **no npm dependencies**, so no `npm install` is required.

## 2. Transfer and install on the offline machine

Requirements: Node.js ≥ 20 (`node --version`). Copy the tarball, extract, then:

```bash
tar -xzf blood-super-skill.tar.gz
cd blood-super-skill
./install.sh --harness opencode,claude,codex,generic
# or project-local:
./install.sh --project --harness opencode,claude
```

The installer only creates symlinks and one CLI symlink in `~/.local/bin`.
If symlinks are not usable (some Windows setups), copy the `skills/bloodlang*`
folders into the harness skills directory and invoke the CLI/MCP with `node`
using absolute paths.

## 3. MCP without the installer

Register the server directly (all paths absolute):

```json
{ "mcpServers": { "bloodlang": { "command": "node", "args": ["/opt/blood-super-skill/mcp/server.mjs"] } } }
```

OpenCode uses the `mcp` key shape from `adapters/opencode-mcp.json`; Codex uses
`adapters/codex-config.toml.snippet`.

## 4. What works offline

- All `bloodlang` CLI commands except `sync`.
- All MCP tools (`search`, `read`, `guide`, `route`, `status`).
- Agent Skills discovery and progressive disclosure.

What does **not** work without network: `sync` (upstream refresh), installing the
Blood compiler itself, and any Blood package download (`blood pkg add`). The Blood
toolchain is a separate install — see `knowledge/upstream/blood-core/README.md`.

## 5. Verify

```bash
bloodlang status
bloodlang guide list
printf '%s\n' '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}' | node mcp/server.mjs
```