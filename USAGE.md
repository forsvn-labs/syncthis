# Usage

Install an Agent Plugin in one coding agent, then sync, adapt, enable, and verify
it in every other supported agent.

## Start

```sh
npm install -g @forsvn/syncthis   # Node 22+
syncthis plugins list
syncthis sync --dry-run
syncthis sync
```

Run `syncthis` with no arguments to open the interactive plugin hub.

## Features

### Sync

`syncthis sync [--dry-run]` reads installed plugins from Claude Code, Codex,
GitHub Copilot, and Grok Build. It stores each plugin in a managed package
store, installs it natively where a target has a proven plugin ABI, adapts it
where not, and reads each native target again to verify. Sync is additive and
never uninstalls. `--dry-run` never writes.

Each plugin-target gets one outcome: `native`, `adapted`, `partial`, `blocked`,
or `unsupported`.

### Plugin hub

`syncthis` with no arguments opens an Ink hub with six actions: Installed
plugins, Sync plugins, Configure plugins, Doctor, Remove plugins, and Update
Syncthis. Every write shows a preview and needs a confirmation key.

### Enable and disable

`syncthis plugins enable|disable <name…> --all | --agents <a,b,c>` turns
plugins on or off through each agent's own CLI, then verifies with a fresh read.
Only Claude Code accepts `--scope user|project|local`.

### Remove

`syncthis plugins rm <name…> --all | --agents <a,b,c>` shows the exact change
set and needs confirmation or `--yes`. It keeps modified conflicts and content
another plugin owns. `--keep-data` works only for Claude Code and Grok Build.

### Doctor

`syncthis doctor` is a read-only report of source health, native state, host
paths, and the sync preview. It exits non-zero when anything is blocked.

### Update

`syncthis update [--dry-run]` updates the CLI. `syncthis version` prints it.

## Limits

- Native and readable: Claude Code, Codex, GitHub Copilot, Grok Build.
- Adapted only: Cursor, OpenCode, Hermes Agent, Gemini CLI, Kimi CLI, Antigravity, Windsurf, OpenClaw, Goose, Pi, Cline, Prime Agent.
- Cursor is write-only. A push there is `adapted`, never verified native.
- The documented commands do not browse or install plugins from the internet. Hidden compatibility paths `plugins add` and `plugins mirror` remain.

Full command reference and host matrix: [app/README.md](app/README.md).
