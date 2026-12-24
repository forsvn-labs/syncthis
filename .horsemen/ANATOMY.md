# Anatomy

Syncthis runs on the user's machine. The CLI and terminal hub share the
same code to read plugin records, preview changes and check the result.
There is no Syncthis server. `app/` is part of this repository.

## Stack

| ID | Version | Job | Source |
| --- | --- | --- | --- |
| `runtime:node` | >=22 | Run the installed CLI with Ink | [Engines](../app/package.json) |
| `runtime:bun` | >=1.0.0 | Run TypeScript, tests and the bundle build | [Scripts](../app/package.json) |
| `manager:bun` | 1 | Install development packages and run scripts | [Manifest](../app/package.json) |
| `manager:npm` | managed | Install and update the public CLI | [Update plan](../app/src/self-update.ts) |
| `npm:typescript` | ^5 | Check types without writing JavaScript | [Scripts](../app/package.json) |
| `npm:@types/bun` | 1 | Type Bun APIs | [Lock](../app/bun.lock) |
| `npm:@types/js-yaml` | ^4.0.9 | Type YAML reads and writes | [Manifest](../app/package.json) |
| `npm:@types/react` | ^19.2.14 | Type hub components | [Manifest](../app/package.json) |
| `npm:ink` | ^7.0.2 | Draw terminal views and read keys | [Manifest](../app/package.json) |
| `npm:react` | ^19.2.6 | Manage hub views and state | [Manifest](../app/package.json) |
| `npm:js-yaml` | ^4.1.0 | Read Goose and Hermes YAML | [Manifest](../app/package.json) |
| `npm:json5` | ^2.2.3 | Read OpenClaw and Copilot settings | [Manifest](../app/package.json) |
| `npm:smol-toml` | ^1.3.1 | Read Codex and Grok configuration | [Manifest](../app/package.json) |
| `npm:oxlint` | 1.81.0 | Lint the package | [Manifest](../app/package.json) |
| `npm:@oxlint/plugins` | 1.81.0 | Support local lint rules | [Manifest](../app/package.json) |
| `npm:deepsec` | ^1.1.13 | Run separate code scans outside the CLI | [Review workspace](../app/.deepsec/package.json) |
| `manager:pnpm` | managed | Declare an empty package list for the review workspace | [Workspace](../app/.deepsec/pnpm-workspace.yaml) |
| `cli:claude` | managed | Read and change scoped Claude Code plugins | [Claude Code](../app/src/plugins/claude.ts) |
| `cli:codex` | managed | List and configure Codex plugins | [Codex](../app/src/plugins/codex.ts) |
| `cli:copilot` | managed | Check GitHub Copilot installations | [Copilot](../app/src/plugins/copilot.ts) |
| `cli:grok` | managed | Check Grok Build plugins by repository | [Grok Build](../app/src/plugins/grok.ts) |
| `cli:npx` | managed | Run external plugin and skill tools | [Target selection](../app/src/plugins/targets.ts) |
| `npm:plugins` | 1.3.4 | Provision plugins with a fixed installer version | [Command builder](../app/src/plugins/shell.ts) |
| `npm:skills` | managed | List, add and remove adapted skills | [Skills](../app/src/skills.ts) |
| `service:npm` | managed | Distribute the package | [Publication settings](../app/package.json) |
| `service:github` | managed | Host code, issues and release tags | [Repository](../app/package.json) |
| `cli:git` | managed | Locate the repository root in the old mirror helper | [Mirror](../scripts/publish-mirror.sh) |
| `cli:bash` | managed | Run demo and legacy mirror scripts | [Demos](../app/docs/demos/build.sh), [mirror](../scripts/publish-mirror.sh) |
| `cli:publish-public-mirror.sh` | managed | Historical export helper, absent from this checkout | [Old caller](../scripts/publish-mirror.sh) |
| `cli:command` | managed | Check for VHS and Bun in Bash | [Demos](../app/docs/demos/build.sh) |
| `cli:mktemp` | managed | Allocate a temporary launcher directory | [Demos](../app/docs/demos/build.sh) |
| `cli:cat` | managed | Write the demo launcher | [Demos](../app/docs/demos/build.sh) |
| `cli:chmod` | managed | Make the launcher executable | [Demos](../app/docs/demos/build.sh) |
| `cli:mkdir` | managed | Create the demo output directory | [Demos](../app/docs/demos/build.sh) |
| `cli:shopt` | managed | Let Bash skip an empty set of tapes | [Demos](../app/docs/demos/build.sh) |
| `cli:dirname` | managed | Resolve the demo script directory | [Demos](../app/docs/demos/build.sh) |
| `cli:basename` | managed | Derive recording names from tapes | [Demos](../app/docs/demos/build.sh) |
| `cli:rm` | managed | Clear the temporary demo home and launcher | [Demos](../app/docs/demos/build.sh) |
| `cli:vhs` | managed | Record terminal demos from tapes | [Demos](../app/docs/demos/build.sh) |

Lock inventories: [CLI](../app/bun.lock) · [review tools](../app/.deepsec/bun.lock)

## Map

- [Command router](../app/bin/syncthis.ts) and [Ink hub](../app/src/control-center.tsx) call [sync](../app/src/sync.ts) and [Doctor](../app/src/plugins/doctor-report.ts).
- [Inventory](../app/src/plugins/inventory.ts) identifies the source. The [package store](../app/src/plugins/store.ts) keeps a copy independent of the agent cache.
- [Reconciliation](../app/src/plugins/reconcile.ts) chooses a native install or an adaptation. [Host paths](../app/src/plugins/host-map.ts) guide [managed writes](../app/src/plugins/host-sync.ts).
- [Activation](../app/src/plugins/activation.ts) and [removal](../app/src/plugins/uninstall.ts) check the selected agents again. [Outcomes](../app/src/plugins/outcome.ts) classify each result.
- [Tests](../app/tests/) cover command routing, changes to agent state and conflicts. [Custom rules](../app/tools/oxlint/) extend [Oxlint](../app/.oxlintrc.json).

## How it connects

```mermaid
flowchart LR
  User -->|List or sync| UI[CLI or hub]
  UI -->|Read installed plugins| Inventory
  Agents[Local agent CLIs] -->|Native records| Inventory
  Inventory -->|Plugin sources| Plan
  Plan -->|Dry run| UI
  Plan -->|Apply| Store[Local package store]
  Store -->|Native install| Agents
  Store -->|Adapt compatible content| Files[Agent directories]
  Agents -->|Fresh read| Report
  Files -->|Adaptation result| Report
  Report -->|One outcome per plugin and target| User
```

```mermaid
flowchart LR
  GitHub -->|Source and lock| Bun
  Bun -->|Test, lint and check types| Checks
  Checks -->|Build after checks pass| Bundle[dist/syncthis.mjs]
  Bundle -->|Maintainer publishes package| npm
  npm -->|Install or update| Node[Node CLI]
```

| Caller | Destination | Data or action | Account |
| --- | --- | --- | --- |
| Local adapters | `cli:claude` | Read plugin records and change the selected scope | `none` |
| Local adapters | `cli:codex` | List, add or remove a plugin | `none` |
| Local adapters | `cli:copilot` | Read and update native installations | `none` |
| Local adapters | `cli:grok` | Check source identity before removal | `none` |
| Installer and updater | `service:npm` | Fetch public packages | `none` |
| Release maintainer | `service:npm` | Publish the tested bundle | `publisher` |
| Release maintainer | `service:github` | Push the matching version tag | `maintainer` |

## Run

1. From `app/`, run `bun install` and `bun bin/syncthis.ts help`. Check for the plugin command list.
2. Run `bun run test`, `bun run lint` and `bun run typecheck`. Each must exit with status 0.
3. Run `bun run build`. The [build script](../app/scripts/build.ts) replaces `dist/`. Check that `node dist/syncthis.mjs version` matches `package.json`.
4. For a release, tag the tested commit `vX.Y.Z` and publish the package from `app/`. Compare `npm view @forsvn/syncthis version` with the tag without `v`. The old mirror helper is not a release step.

## Accounts

| Alias | Service ID | Environment | Owner and role | Access route | Credential name |
| --- | --- | --- | --- | --- | --- |
| `publisher` | `service:npm` | Public package | Package maintainer with publish rights | Request package access from its maintainers | npm sign-in |
| `maintainer` | `service:github` | Source repository | Repository maintainer with tag rights | Request write access from the repository owner | GitHub sign-in |

Local commands use the user's agent setup. Syncthis needs no separate login.
Keep private paths, account identifiers and credentials out of public records.

## Sources

- Read the [product contract](../app/docs/plugin-product-contract.md) before changing discovery, adaptation, verification or outcomes. [Agent Plugins](https://agent-plugins.org/) defines the package format.
- Check the [directory map](../docs/pr/host-map.html) against the source before changing paths. `.syncthis-managed.json` marks managed copies. Directory presence cannot prove activation.
- [Host limits](../app/README.md#compatibility-honesty): keep Cursor `adapted` without a native read. Refuse ambiguous Grok Build removals because they affect the whole repository.
- [Compatibility](../app/README.md#compatibility-note): preserve `syncthis`, config paths, `SYNCTHIS_*` variables and `.syncthis.bak` names.
- Compare [npm](https://www.npmjs.com/package/@forsvn/syncthis) with [GitHub releases](https://github.com/forsvn-labs/syncthis/releases) to verify delivery. See [original files](BINARY.md) for project media.
