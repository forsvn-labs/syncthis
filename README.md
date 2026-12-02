# Syncthis

Cross-client sync, adaptation, and verification for installed Agent Plugins.

- [VISION.md](VISION.md): users, intended outcomes, and scope.
- [USAGE.md](USAGE.md): commands and what each one does.
- [PROGRESS.md](PROGRESS.md): shipping, next, and shipped work.
- [ANATOMY.md](ANATOMY.md): architecture, repository map, and external sources.

## Run from source

Use Bun for development and Node 22+ for the installed CLI.

```bash
cd app
bun install
bun bin/syncthis.ts help
bun run test
bun run lint
bun run typecheck
bun run build
```

Published usage: `npm install -g @forsvn/syncthis`, then
`syncthis plugins list` or `syncthis sync --dry-run`.
[app/README.md](app/README.md) covers commands and confirmations;
[CHANGELOG.md](CHANGELOG.md) links versioned releases. This repository
owns source; mirror-export scripts are historical helpers.
