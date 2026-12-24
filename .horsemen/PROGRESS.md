# Progress

## 2026-12-13

**Shipped:** Nothing shipped to npm today. The latest release is 0.21.0.
The owner approved the [vision](VISION.md#our-mission) and [decisions](DESIGN.md#owner-decisions--2026-12-13) to keep the house colors and terminal font, use the README and npm as public entry points, and require evidence of use before another release.

**For people:** You can inspect installed plugins in the hub. The new directory map, Doctor table, skill paths and removal of managed copies are in source only.

**Next:** The owner will check reports from package users for evidence of use. Before another release, the maintainer must resolve the existing lint errors, run the [package checks](ANATOMY.md#run) and compare the next npm version with its tag.

**Blocked:** Another release needs evidence of use. The [June plan](../app/docs/plans/2026-06-20-001-feat-unified-add-verb-positioning-plan.md) called for archiving the project without traction by August 1, or earlier if executor.sh added Claude plugin support. The package fails `bun run lint`. To verify Cursor activation, maintainers still need a repeatable way to read its active plugins.

**Proof:** [Published package](https://www.npmjs.com/package/@forsvn/syncthis/v/0.21.0) · [Unreleased changes](../app/CHANGELOG.md#unreleased) · [Cursor limits](../app/README.md#compatibility-honesty)

### Backlog

Collect [reports from package users](https://github.com/forsvn-labs/syncthis/issues).
Fix confirmed gaps in how agents handle plugins. Add an agent only when tests show which capabilities it preserves.

## 2026-12-04

**Shipped:** Internal only. Contributors can find the terminal colors and the reasons for them in the design records.

**For people:** The unused brand template is gone. There is no separate design canvas.

**Next:** Not recorded

**Blocked:** Not recorded

**Proof:** [Design records](https://github.com/forsvn-labs/syncthis/commit/9badca7) · [Design rules](DESIGN.md#colors)

## 2026-08-26

**Shipped:** Run `syncthis` to open the plugin hub. You can now turn plugins on or off by agent.

**For people:** Use Node.js 22 or later. Review the exact commands before you confirm.

**Next:** Not recorded

**Blocked:** Not recorded

**Proof:** [v0.21.0](https://github.com/forsvn-labs/syncthis/releases/tag/v0.21.0) · [Try it](FEATURES.md#open-the-plugin-hub) · [Try it](FEATURES.md#enable-or-disable-a-plugin)

## 2026-08-25

**Shipped:** The product name is Syncthis again. The interactive controls now ask for confirmation before a write.

**For people:** You can review the plan and cancel without changing your setup.

**Next:** Not recorded

**Blocked:** Not recorded

**Proof:** [0.20.0 notes](../app/CHANGELOG.md#0200--2026-08-25) · [npm release](https://www.npmjs.com/package/@forsvn/syncthis/v/0.20.0) · [Try it](FEATURES.md#open-the-plugin-hub)

## 2026-08-11

**Shipped:** Removal now reaches the selected Pi and Cline installations.

**For people:** Syncthis checks each agent again before it reports success. You can see if any content remains.

**Next:** Not recorded

**Blocked:** Not recorded

**Proof:** [v0.19.0](https://github.com/forsvn-labs/syncthis/releases/tag/v0.19.0) · [Try it](FEATURES.md#remove-a-plugin)

## 2026-08-10

**Shipped:** Sync finds plugins in every readable agent and reports one outcome per target. Grok Build can use native plugins. Prime Agent receives compatible skills.

**For people:** You can see which parts of a plugin work when you switch agents.

**Next:** Not recorded

**Blocked:** Not recorded

**Proof:** [v0.18.0](https://github.com/forsvn-labs/syncthis/releases/tag/v0.18.0) · [Try it](FEATURES.md#sync-installed-plugins) · [v0.17.0](https://github.com/forsvn-labs/syncthis/releases/tag/v0.17.0) · [Try it](FEATURES.md#list-installed-plugins)
