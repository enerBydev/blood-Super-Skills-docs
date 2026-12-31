# Publishing and registering the skill

The aggregator repo `enerBydev/MySuperSkills` tracks each SuperSkill as a git
submodule. This folder is developed standalone first; publishing creates its own
repository.

## 1. Create the standalone repository (one time)

```bash
cd blood-super-skill
git init -b main
git add -A
git commit -m "feat: BloodLang SuperSkill 0.1.0"

gh repo create enerBydev/blood-Super-Skills \
  --public --source=. --remote=origin --push \
  --description "Universal living Blood/BloodLang knowledge SuperSkill: router + 5 domain skills, verified bundle, BM25 MCP/CLI, auto-sync CI."
```

The local `gh` account (`enerBydev`) already has `repo` + `workflow` scopes.

## 2. Enable automated PRs for the sync workflow

In the new repo: **Settings → Actions → General → Workflow permissions**

- Read and write permissions
- Allow GitHub Actions to create and approve pull requests

The sync workflow uses the built-in `GITHUB_TOKEN`. If your org disallows PR
creation by Actions, add a fine-grained PAT as secret `GH_TOKEN` and replace the
`GH_TOKEN` env in `blood-sync.yml`.

## 3. Register as a submodule in MySuperSkills

```bash
cd ..   # /home/enerby/Github_Proyectos/skills/enerBySuperSkills
git submodule add https://github.com/enerBydev/blood-Super-Skills.git blood-super-skill
# .gitmodules gets a [submodule "blood-super-skill"] section; set branch = main
git add .gitmodules blood-super-skill
git commit -m "feat(blood): add blood-super-skill submodule"
```

Until published, the skill works directly from this folder (the installer uses
absolute symlinks).

## 4. Release flow

1. Land changes on `dev` or `main` (CI must be green).
2. Bump `VERSION`, `package.json#version`, `.claude-plugin/plugin.json#version`.
3. Update `CHANGELOG.md`.
4. Tag `vX.Y.Z` and create a GitHub Release (optionally attach a tarball of the
   repo; the committed `knowledge/` makes it self-contained).
5. In `MySuperSkills`: `git submodule update --remote blood-super-skill` then
   commit the new gitlink.

## 5. Trigger a knowledge sync immediately

```bash
gh workflow run blood-sync.yml -R enerBydev/blood-Super-Skills
# or notify from an external release watcher:
gh api repos/enerBydev/blood-Super-Skills/dispatches \
  -f event_type=blood-release -f client_payload[tag]=v0.0.29
```

## 6. Distribution to skill marketplaces (optional)

- Claude Code plugin marketplace: `.claude-plugin/marketplace.json` is included;
  add the repo to a marketplace index.
- OpenCode / generic Agent Skills: the `skills/` directory follows the standard
  layout; users run `./install.sh` or symlink into `~/.config/opencode/skills`.
- npm: `package.json` is publish-ready (`blood-super-skills`), but the primary
  distribution is git/submodule because the knowledge bundle is data-heavy.