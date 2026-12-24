---
name: Syncthis
description: "Inspect installed plugins and preview changes in a terminal."
colors: {}
typography: {}
rounded: {}
spacing: {}
---

# Syncthis design

## Overview

Show installed plugins first. Give each plugin and agent pair the same
outcome in the hub and the command output. Let the user see what would
change before they make a choice.

## Colors

- In [0.21.0](https://github.com/forsvn-labs/syncthis/blob/v0.21.0/src/control-center.tsx), use terminal cyan for the active row and wordmark. Show the selected row in bold.
- Use yellow for a warning and red for a blocked action. Include the reason in words so the user does not need color to read the result.
- Dim hints and descriptions. Keep important actions in the footer.
- The [unreleased palette](../app/src/cli/palette.ts) defines forest `#5D7A58`, cream `#E8E0D4` and ink `#2A2724`. Forest is the primary accent for the wordmark, active row and recommended next step.

## Typography

Use the terminal font and its fallbacks. Render `SYNCTHIS` as text.
The package ships no fonts. Terminal controls and Markdown have no CSS
tokens, corner radii or font licenses.

## Layout

- Reserve five rows for the header, tagline, margins and footer. Keep the warning first on short screens.
- Subtract two padding columns before truncating paths. Hide the screen title if only the wordmark fits.
- Show `↑ N more` or `↓ N more` when a list continues outside the visible rows.
- Use [layout tests](../app/tests/tui-layout.test.ts) to check narrow and short terminals.

## Components

- Use arrow keys to move, Enter to open and `b` to return. Show the available keys on each screen.
- Show the selected plugins, agents and planned action before asking for confirmation. Use `y` to confirm or `n` to return to the preview.
- Start each [sync row](../app/src/cli/plugin-outcomes.ts) with the outcome. Keep the reason on the same line.
- In Markdown, put the install command and read-only preview before the command that applies changes.

## Do's and Don'ts

- Do distinguish a plugin found on disk from one the agent reports as active.
- Don't mark Cursor as native after a copy. State that Syncthis cannot verify activation.
- Don't hide a blocked or unsupported action behind a color or symbol alone.

## Versions

| Version | Surface | Status | Frames | Notes |
| --- | --- | --- | --- | --- |
| 0.21.0 | Hub and welcome | production | None | [Cyan hub](https://github.com/forsvn-labs/syncthis/blob/v0.21.0/src/control-center.tsx) and [gradient welcome](https://github.com/forsvn-labs/syncthis/blob/v0.21.0/src/welcome.tsx) |
| Forest | Hub and welcome | candidate | None | [Source change](https://github.com/forsvn-labs/syncthis/commit/7355f81), [unreleased](../app/CHANGELOG.md#unreleased) |
| 0.21.0 | Command output | production | None | [Outcome rows](https://github.com/forsvn-labs/syncthis/blob/v0.21.0/src/cli/plugin-outcomes.ts) |
| 0.21.0 | npm page | production | None | [Published package](https://www.npmjs.com/package/@forsvn/syncthis/v/0.21.0) |
| Markdown | Repository welcome | production | None | [Public README](https://github.com/forsvn-labs/syncthis#readme) |

## Surface map

| Surface | Where in code | Canvas page |
| --- | --- | --- |
| Hub and welcome | [Hub](../app/src/control-center.tsx) and [welcome](../app/src/welcome.tsx) | None |
| Command output | [Router](../app/bin/syncthis.ts) and [reports](../app/src/cli/render-plugins.ts) | None |
| npm page | [Package README](../app/README.md) | None |
| Repository welcome | [README](../README.md) | None |

## Taste and rationale

- **Preference:** Keep a quiet FORSVN terminal. The [September palette change](https://github.com/forsvn-labs/syncthis/commit/7355f81) replaces neon cyan and green with the house paper colors.
- **Voice:** Use the [Syncthis name](../app/CHANGELOG.md#0200--2026-08-25) and the literal promise “Install a plugin once. Use it everywhere.”

### Owner decisions · 2026-12-13

- Preserve supported capabilities. Show losses in the preview so people can decide [before sync](VISION.md#our-mission).
- Keep the FORSVN colors and the terminal font. The [design record](https://github.com/forsvn-labs/syncthis/commit/9badca7) lists no separate canvas.
- Keep the [README](../README.md) and [npm page](https://www.npmjs.com/package/@forsvn/syncthis) as public entry points. The [landing page](../ops/README.md#wiring) stays retired.
- Confirm [evidence of use](PROGRESS.md#2026-12-13) before another release.
