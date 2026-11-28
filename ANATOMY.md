# Anatomy

This public repository owns the `@forsvn/syncthis` source. `app/` is a code
subtree, not a separate Git repository. npm is a distribution.

## Tech stack

- **CLI and development:** TypeScript on Bun for development and build; Node 22+ for the installed CLI. The [package manifest](app/package.json) is the authority for the runtime minimums, commands, and packaging. The interactive hub uses React and Ink from the development/build toolchain.
- **State and integration:** host files, directories, metadata and plugin conventions are the boundaries; no hosted service or shared database. Inventory and adapters normalize client capabilities; verify final state by reading the client's own stores.
- **Verification:** Bun test/lint/typecheck/build scripts under `app/`; the package README documents compatibility and launch commands.

### Runtime and delivery evidence

The interactive hub uses React and Ink from the Bun build tooling; the shipped CLI is a Node.js package. `app/.deepsec` is an isolated review tool, not a runtime dependency of the CLI. Host integrations use the client’s state files; no hosted state service is required. [PROGRESS.md](PROGRESS.md) records release 0.21.0 and keeps native Cursor activation unverified.

### Direct dependencies

Declared specs come from the named manifests. Locked entries are checkout resolutions, not reports of installed or deployed versions. A range, optional package, or local fixture is not a production claim.

**[`app/.deepsec/package.json`](app/.deepsec/package.json)**

Lock evidence: [`app/.deepsec/bun.lock`](app/.deepsec/bun.lock).

| Package | Declared | Locked | Scope | Role |
| --- | --- | --- | --- | --- |
| `deepsec` | `^1.1.13` | `1.1.13` | Runtime | Repository security review tooling |

**[`app/package.json`](app/package.json)**

Runtime constraints: `node >=22`, `bun >=1.0.0`.
Lock evidence: [`app/bun.lock`](app/bun.lock).

| Package | Declared | Locked | Scope | Role |
| --- | --- | --- | --- | --- |
| `@oxlint/plugins` | `1.81.0` | `1.81.0` | Development | Lint plugin API |
| `@types/bun` | `latest` | `1.3.13` | Development | TypeScript declaration support |
| `@types/js-yaml` | `^4.0.9` | `4.0.9` | Development | TypeScript declaration support |
| `@types/react` | `^19.2.14` | `19.2.14` | Development | TypeScript declaration support |
| `ink` | `^7.0.2` | `7.0.2` | Development | Terminal UI |
| `js-yaml` | `^4.1.0` | `4.1.1` | Development | YAML parsing |
| `json5` | `^2.2.3` | `2.2.3` | Development | JSON5 parsing |
| `oxlint` | `1.81.0` | `1.81.0` | Development | Linting |
| `react` | `^19.2.6` | `19.2.6` | Development | React view layer |
| `smol-toml` | `^1.3.1` | `1.6.1` | Development | TOML parsing |
| `typescript` | `^5` | `5.9.3` | Host / peer | Type checking and compilation |

## At a glance

```text
app/bin/                         CLI entrypoint
app/src/                         Shared services and interactive hub
app/tests/                       CLI, target, safety, and drift regressions
app/docs/                        Product and capability contracts
app/scripts/build.ts             Distribution build
docs/                            Repository-level project context
ops/                             Product metadata and operations
brand/                           Identity context
scripts/publish-mirror.sh        Historical export helper
favicon.png               Project icon
```

## Code

| Path | Responsibility |
| --- | --- |
| `app/bin/syncthis.ts` | Route CLI commands to shared services |
| `app/src/control-center.tsx` | Interactive plugin hub using the same services |
| `app/src/sync.ts` | Cross-target coordination |
| `app/src/plugins/inventory.ts` | Native source discovery and provenance |
| `app/src/plugins/reconcile.ts` | Plans and target reconciliation |
| `app/src/plugins/activation.ts` | Guarded native lifecycle actions and verification |
| `app/src/plugins/host-map.ts` | Per-agent load paths and ABI |
| `app/src/plugins/host-sync.ts` | Managed directory drops |
| `app/src/plugins/outcome.ts` | Canonical outcome vocabulary |
| `app/src/plugins/secure-tree.ts` | Source tree safety |
| `app/src/doctor.ts` | Drift diagnostics |

From `app/`: `bun install`, `bun bin/syncthis.ts help`, `bun run test`,
`bun run lint`, `bun run typecheck`, and `bun run build`.
Development uses Bun. The installed CLI requires Node 22+.

## Read before changing

- [Product contract](app/docs/plugin-product-contract.md) before changes to
  plugin discovery, adaptation, outcomes, or native lifecycle behavior.
- [Package README](app/README.md) before changes to commands, confirmation,
  or compatibility behavior.

Where new work goes:

| To add | Put it in |
| --- | --- |
| A plugin target or lifecycle change | `app/src/plugins/` |
| A hub interaction | `app/src/control-center.tsx`, using shared services |
| A behavior regression check | `app/tests/` |
| A code-dependent product contract | `app/docs/` |
| Research or verification captures | Existing Drive routes in [BRAIN.md](BRAIN.md) |

Conventions: inventory identifies installed plugins and provenance.
Reconciliation plans target outcomes. Adapters apply supported capabilities,
and native lifecycle services verify with a fresh authoritative read.

## Knowledge

| Location | Contents |
| --- | --- |
| drive:forsvn/syncthis | Private client-contract research, planning, and captures; resolve in the owner's private registry, then open `OPEN THIS.md` |
| `app/docs/` | Bundled contracts and code-dependent documentation |
| `docs/pr/host-map.html` | Host-directory mapping reference |
| Each client's existing store | Client state; a Drive note does not make it authoritative |

New knowledge follows the save rules in [BRAIN.md](BRAIN.md).

## Other documents

- [README.md](README.md): source setup and checks.
- [app/README.md](app/README.md): public commands and confirmations.
- [CHANGELOG.md](CHANGELOG.md): recorded deliveries. [app/CHANGELOG.md](app/CHANGELOG.md): detailed version history and legacy Unreleased section.
- [PROGRESS.md](PROGRESS.md): current state, release gates, and deferred work.
- `AGENTS.md` and `CLAUDE.md`: agent entrypoints.
