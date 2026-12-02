# Anatomy

A TypeScript CLI and Ink hub, published to npm as `@forsvn/syncthis`. It reads
and writes each coding agent's own plugin state; there is no hosted service.
Public source: [forsvn-labs/syncthis](https://github.com/forsvn-labs/syncthis).
`app/` is a subtree, not a separate repository.

## Stack

- Language: TypeScript. Bun for development and build; Node 22+ for the installed CLI, because Ink 7 needs it.
- UI: React and Ink for the interactive hub.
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

1. Inventory reads installed plugins from readable native hosts.
2. Each plugin is copied into the content-addressed package store.
3. Reconcile plans one outcome per plugin-target; apply runs each target's own installer or adaptation.
4. Activation reads every readable target again. An installer exit code is never proof.

## Run

- Dev: `cd app && bun install && bun bin/syncthis.ts help`
- Test: `bun run test`, `bun run lint`, `bun run typecheck` in `app/`.
- Build: `bun run build` (`app/scripts/build.ts`).
- Ship: tag `vX.Y.Z` and publish to npm. Check that the npm version matches the tag. `scripts/publish-mirror.sh` is an old helper.

## Sources

- Google Drive project `forsvn/syncthis`: client-contract research, compatibility research, and verification captures. Open `OPEN THIS.md` first. Access: Hung's personal account; resolve with `python3 drive_projects.py forsvn/syncthis` in the private tools repository.
- npm package: [@forsvn/syncthis](https://www.npmjs.com/package/@forsvn/syncthis).

## Gotchas

- This repository is public. Keep folder IDs, mounted paths, and credentials out of it.
- Directory presence is inventory, not native activation.
- Cursor lists `~/.cursor/plugins/local` but has no native read-back. Keep it `adapted`.
- Grok Build removal is repository-wide; Syncthis refuses ambiguous removals to protect unrelated plugins.
- Keep the `syncthis` executable, config paths, `SYNCTHIS_*` variables, and `.syncthis.bak` names stable.
