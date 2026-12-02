# Anatomy

A TypeScript CLI and Ink hub, published to npm as `@forsvn/syncthis`. It reads
and writes each coding agent's own plugin state; there is no hosted service.
Public source: [forsvn-labs/syncthis](https://github.com/forsvn-labs/syncthis).
`app/` is a subtree, not a separate repository.

## Stack

- Language: TypeScript 5. Bun 1 for development, tests, and build; Node 22+ for the installed CLI, because Ink 7 needs it.
- UI: React 19 and Ink 7 for the interactive hub, bundled at build time.
- Lint: oxlint 1, with custom rules in `app/tools/oxlint/`.
- State: each agent's own files and CLIs. Syncthis keeps a managed package store and `.syncthis-managed.json` markers.
- `app/.deepsec/`: a separate review tool, not a CLI dependency.

## Map

- `app/bin/syncthis.ts`: routes CLI commands to shared services.
- `app/src/control-center.tsx`: the hub. It uses the same services as the CLI.
- `app/src/plugins/inventory.ts`: native discovery and provenance.
- `app/src/plugins/reconcile.ts`: plans and target reconciliation.
- `app/src/plugins/activation.ts`: guarded native lifecycle actions and verification.
- `app/src/plugins/host-map.ts`, `host-sync.ts`: per-agent load paths and managed directory drops.
- `app/src/plugins/outcome.ts`: the five canonical outcomes.
- `app/src/doctor.ts`: drift diagnostics.
- `app/tests/`: CLI, target, safety, and drift regressions.
- `app/docs/plugin-product-contract.md`: the product contract. Read it before changing discovery, adaptation, outcomes, or lifecycle.
- `docs/pr/host-map.html`: host-directory map reference.

## How it connects

```mermaid
flowchart LR
  CLI["CLI<br>app/bin/syncthis.ts"] --> Services
  Hub["Ink hub<br>app/src/control-center.tsx"] --> Services
  subgraph Services["Shared services"]
    Inv["Inventory<br>plugins/inventory.ts"] --> Store["Package store"]
    Store --> Rec["Reconcile<br>plugins/reconcile.ts"]
    Rec --> Apply["Native install or adaptation<br>plugins/host-sync.ts"]
    Apply --> Act["Activation and verify<br>plugins/activation.ts"]
  end
  Hosts[("Agent plugin state<br>Claude Code, Codex, Copilot, Grok Build")] --> Inv
  Apply --> Hosts
  Act -->|fresh read| Hosts
  Adapted[("Adapted targets<br>Cursor, OpenCode, and others")]
  Apply --> Adapted
  Doctor["Doctor<br>app/src/doctor.ts"] --> Inv
```

Each plugin-target gets one outcome from `plugins/outcome.ts`. An installer exit code is never proof; only the fresh read counts.

## Run

- Dev: `cd app && bun install && bun bin/syncthis.ts help`
- Test: `bun run test`, `bun run lint`, `bun run typecheck` in `app/`.
- Build: `bun run build` (`app/scripts/build.ts`).
- Ship: tag `vX.Y.Z` and publish to npm. Check that the npm version matches the tag. `scripts/publish-mirror.sh` is an old helper.

## Sources

- Google Drive project `forsvn/syncthis`: client-contract research, compatibility research, and verification captures. Open `OPEN THIS.md` first. Access: the owner's authorized personal account; resolve with `python3 drive_projects.py forsvn/syncthis` in the private tools repository.
- npm package: [@forsvn/syncthis](https://www.npmjs.com/package/@forsvn/syncthis).

## Gotchas

- This repository is public. Keep folder IDs, mounted paths, and credentials out of it.
- If Drive access fails, ask the owner for the folder. Do not change accounts, sharing, or credentials to make a link work.
- Directory presence is inventory, not native activation.
- Cursor lists `~/.cursor/plugins/local` but has no native read-back. Keep it `adapted`.
- Grok Build removal is repository-wide; Syncthis refuses ambiguous removals to protect unrelated plugins.
- Keep the `syncthis` executable, config paths, `SYNCTHIS_*` variables, and `.syncthis.bak` names stable.
