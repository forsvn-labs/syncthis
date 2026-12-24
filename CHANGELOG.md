# Syncthis changelog

## Unreleased

### Added

- [Doctor](.horsemen/FEATURES.md#diagnose-a-blocked-sync) lists plugin, skill and MCP paths for each agent. A directory alone does not prove activation.

### Changed

- [Sync](.horsemen/FEATURES.md#sync-installed-plugins) uses agent-specific directories for local packages and skills. Cursor receives compatible local plugins in `~/.cursor/plugins/local` and stays `adapted`.
- [Removal](.horsemen/FEATURES.md#remove-a-plugin) can delete managed plugin and skill copies. It leaves unmanaged neighbors in place.
- The [hub](.horsemen/FEATURES.md#open-the-plugin-hub) and welcome screen use a forest accent instead of neon colors.

[Source changes](app/CHANGELOG.md#unreleased)

## 0.21.0 — 2026-08-26

### Added

- Run `syncthis` to [inspect installed plugins](.horsemen/FEATURES.md#open-the-plugin-hub) and [enable or disable them](.horsemen/FEATURES.md#enable-or-disable-a-plugin) after a preview.

### Changed

- Install Node.js 22 or later for the hub. The [host matrix](app/README.md#supported-host-matrix) distinguishes native checks from adaptations.

[Release](https://github.com/forsvn-labs/syncthis/releases/tag/v0.21.0) · [npm package](https://www.npmjs.com/package/@forsvn/syncthis/v/0.21.0)

See the [package changelog](app/CHANGELOG.md) for earlier releases and compatibility details.
