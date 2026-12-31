# Blood Super Skills · Public documentation

Public architecture, requirements, API, testing, observability, release and
operator documentation for Blood Super Skills (https://github.com/enerBydev/blood-Super-Skills),
the living BloodLang knowledge SuperSkill for AI agents.

This repository is mounted as the docs/public git submodule of the main
repository. Every document has one home; internal engineering docs live in the
private companion repository enerBydev/blood-Super-Skills-docs-internal.

## Contents

| Document | Scope |
| --- | --- |
| [architecture/ARCHITECTURE.md](architecture/ARCHITECTURE.md) | Architecture goals, layers, data flow, MCP tools, skill topology, security model and extension points. |
| [guides/OFFLINE-INSTALL.md](guides/OFFLINE-INSTALL.md) | Copying and installing the skill on connected and air-gapped machines. |
| [guides/PUBLISHING.md](guides/PUBLISHING.md) | Publishing the skill repository, enabling sync automation and registering it as a submodule. |
| [reference/SKILL-VERSIONING.md](reference/SKILL-VERSIONING.md) | Skill and upstream versioning, lock guarantees, automated updates and rollback. |
| [adr/README.md](adr/README.md) | Architecture Decision Record index and format. |
| [FILE-MANIFEST.md](FILE-MANIFEST.md) | Complete inventory of every file in this repository. |

## Repository rules

Every file in this repository is listed in [`FILE-MANIFEST.md`](FILE-MANIFEST.md).
Relative Markdown links must resolve inside this repository, and documents must
not contain pending placeholder markers. The main repository audits these rules
with `npm run docs:audit` (`node scripts/audit-docs.mjs`).
