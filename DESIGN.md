---
version: alpha
name: Syncthis
description: Terminal colours from app/src/cli/palette.ts. Syncthis has no logo, web surface or type of its own.
colors:
  primary: "{colors.forest}"
  forest: "#5D7A58"
  cream: "#E8E0D4"
  ink: "#2A2724"
---

# Syncthis design

Designs: none. Syncthis has no logo, screens or marketing art, so it has no
Doop canvas. Judgment: [TASTE.md](TASTE.md).

Each token is a constant in [app/src/cli/palette.ts](app/src/cli/palette.ts)
(`colors.forest` is `FOREST`).

## Overview

Terminal-first. The interactive hub
([app/src/control-center.tsx](app/src/control-center.tsx)) and the text and
JSON output are different views of the same outcomes.

## Colors

- Forest marks the wordmark, the active row and the next step.
- Dim text carries hints and descriptions. Yellow marks a warning line.
- Keep inventory, reconciliation, and unsafe or unsupported host states
  distinct without colour alone: use words and symbols too.

## Typography

The terminal's own font. The wordmark is `SYNCTHIS` in bold forest.

## Components

- Long lists show "↑ N more" and "↓ N more" instead of overflowing.
- Interactive writes ask for explicit confirmation.

## Versions

| Version | Status | Doop frame |
| --- | --- | --- |
| Terminal palette: cream, ink, forest | production | none |

## Surface map

| Surface | Version used | Use on |
| --- | --- | --- |
| CLI hub and welcome screen | Terminal palette | |
| npm page and public mirror README | Plain Markdown | |
