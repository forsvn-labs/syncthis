# Syncthis playbook

## Start

Use Node.js 22 or later. Run `npm install -g @forsvn/syncthis`.
Install a plugin in one [readable agent](../app/README.md#supported-host-matrix).
Run `syncthis plugins list`, then `syncthis sync --dry-run` to see what
can move to other agents. Replace `demo` in the examples with a listed name.

## Features

### List installed plugins

1. Run `syncthis plugins list`.
2. Find your plugin under each agent. Check for a blocked read before you
   assume that a plugin is missing.

**Result:** The terminal shows the native state that each agent reports.

**Example:** `syncthis plugins list` prints `Plugins across your agents:` followed by the inventory.

**Tip:** Open **Installed plugins** in the hub to check the version, source and scope when available.

**Limits:** Syncthis can read native state from Claude Code, Codex, GitHub Copilot and Grok Build. Cursor is write-only.

### Open the plugin hub

1. Run `syncthis` in an interactive terminal.
2. Use the arrow keys to highlight **Installed plugins**. Press Enter.
3. Select a plugin and press Enter to inspect it. Press `b` to go back.

**Result:** The detail view shows where the plugin is installed and whether it is enabled.

**Example:** `syncthis` opens **Plugin hub**. Select **Sync plugins** to see **Synchronization preview**. Press `b` to cancel.

**Tip:** Use **Configure plugins**, **Doctor**, **Remove plugins** or **Update Syncthis** for the tasks below. Press `q` at the main menu to quit.

**Limits:** Each interactive write needs a preview and a separate confirmation. Without a terminal, the no-argument command prints help.

### Sync installed plugins

1. Run `syncthis sync --dry-run`. Read each plugin and target pair.
2. If the plan matches your intent, run `syncthis sync` to apply it across supported agents.
3. Check the outcome for each target. Use [Doctor](#diagnose-a-blocked-sync) to investigate failures.

**Result:** Syncthis keeps a local package and installs or adapts it. Each row starts with one outcome:

- `native`: a native plan in a preview, or a fresh read confirms activation after sync.
- `adapted`: the agent can use a compatible form without verified native activation.
- `partial`: some capabilities did not transfer.
- `blocked`: a read, write, installation or check failed.
- `unsupported`: the agent cannot use this form of the plugin.

**Example:** `syncthis sync --dry-run` can show `native      demo → codex — would install`. With no plugins, it reports `no installed plugins discovered`.

**Tip:** In **Sync plugins**, press `a` when available to review the confirmation. Press `y` to apply the full plan.

**Limits:** Sync never removes plugins. Cursor, OpenCode, Hermes Agent, Gemini CLI, Kimi CLI, Antigravity, Windsurf, OpenClaw, Goose, Pi, Cline and Prime Agent receive adaptations only.

### Enable or disable a plugin

1. Run `syncthis plugins enable demo --agents codex --dry-run`. Use `disable` to turn it off instead.
2. Check the planned commands. Repeat without `--dry-run` and enter `y` at `Continue? [y/N]`.
3. Check the result of the fresh read for each selected agent.

**Result:** The agent changes the installed plugin's state or Syncthis explains why it could not verify the change.

**Example:** `syncthis plugins disable demo --agents codex --dry-run` prints `Disable demo:` and the plan or current state.

**Tip:** If several records match, use `name@marketplace`. Omit `--scope` to keep each record's scope.

**Limits:** Choose `--all` or a comma-separated `--agents` list. Only Claude Code alone accepts `--scope user`, `--scope project` or `--scope local`.

### Remove a plugin

1. Run `syncthis plugins rm demo --agents pi,cline --dry-run`. Check the names, agents and files.
2. Repeat without `--dry-run` and enter `y` to confirm.
3. Read the result for each agent. Check any `partial` or `blocked` result before you retry.

**Result:** Syncthis checks the selected agents again. It keeps modified conflicts and content another plugin owns.

**Example:** `syncthis plugins rm demo --agents pi,cline --dry-run` prints `Uninstall demo:` and the proposed changes.

**Tip:** Use `--keep-data` with Claude Code or Grok Build to retain plugin data.

**Limits:** Choose either `--agents` or `--all`. Removal and activation require `--yes` without a terminal. Grok Build cannot safely remove one plugin from a shared repository.

### Diagnose a blocked sync

1. Run `syncthis doctor`.
2. Check **Sources** for blocked reads. Review **Synchronization preview** for the affected plugin and agent.
3. Check that the agent can list its own plugins. Run Doctor again after you restore access.

**Result:** The report shows source health, native state and planned outcomes. A blocked source or preview gives a nonzero exit status.

**Example:** `syncthis doctor` can show `Sources: 4 readable · 0 blocked · 2 plugins · 3 native installs`.

**Tip:** In the hub, select **Doctor** and use the arrow keys to scroll.

**Limits:** Doctor makes no changes. The [unreleased host table](../CHANGELOG.md#unreleased) lists paths, not proof of activation.

### Update Syncthis

1. Run `syncthis version`. Run `syncthis update --dry-run` to see the package command.
2. Check the destination. Run `syncthis update` to install the latest version.
3. Run `syncthis version` again and compare it with the [npm package](https://www.npmjs.com/package/@forsvn/syncthis).

**Result:** The terminal reports the update result and the version you now run.

**Example:** `syncthis version` prints `0.21.0` for that release.

**Tip:** If you have several Node installations, check the preview's `--prefix` against the copy on your path.

**Limits:** This command updates Syncthis itself. Use each agent to acquire plugins. The public commands do not browse a marketplace.

## Command reference

Run `syncthis help` for commands and outcomes. See the [package guide](../app/README.md#public-commands)
for flags. `plugins add` and `plugins mirror` remain for compatibility.
