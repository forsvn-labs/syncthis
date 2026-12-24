# Syncthis

**Install a plugin once. Use it everywhere.**

If you use several coding agents, Syncthis shows which ones can use your
installed plugins. Preview the changes and see which capabilities you would
lose before you sync.

## Quick start

1. Install Node.js 22 or later. Run `npm install -g @forsvn/syncthis`.
2. Run `syncthis plugins list`. Find a plugin you installed in Claude Code,
   Codex, GitHub Copilot or Grok Build.
3. Run `syncthis sync --dry-run`. Check the [outcome for each agent](.horsemen/FEATURES.md#sync-installed-plugins).
   The preview makes no changes.

Run `syncthis` in a terminal to open the interactive hub.

## Explore

- [Use a feature](.horsemen/FEATURES.md) · [Commands and supported agents](app/README.md) · [Release notes](CHANGELOG.md)
- [Our mission](.horsemen/VISION.md) · [What happened today](.horsemen/PROGRESS.md)
- [How it works](.horsemen/ANATOMY.md) · [Design rules](.horsemen/DESIGN.md) · [Original files](.horsemen/BINARY.md)

## Contributing

[Report a problem](https://github.com/forsvn-labs/syncthis/issues) with the
agent, Syncthis version and steps to repeat it. Remove private paths and values.
For a pull request, use Bun 1 or later to run the checks from the repository root:

```sh
cd app
bun install
bun bin/syncthis.ts help
bun run test
bun run lint
bun run typecheck
bun run build
```

## License

[MIT](app/LICENSE)
