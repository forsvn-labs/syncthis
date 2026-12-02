# Vision

Install a plugin once. Use it everywhere.

## Problem

People need to carry one canonical plugin installation across clients. The
outcome that matters most: each plugin's capabilities are preserved where
supported, with drift and capability loss visible before changes are applied.

Done means Syncthis owns discovery, adaptation, configuration, reconciliation,
verification, and reporting, with consistent CLI and interactive hub outcomes.

## Who it is for

- People using several coding agents.

## Principles

- Discover installed plugins from readable native hosts.
- Plan before writes. Apply explicit, reversible changes through the appropriate target contract.
- Verify native activation with a fresh authoritative read. Directory inventory alone never proves activation.
- Cursor remains write-only until a readable, testable lifecycle contract exists.

## Never

- Agent Plugins owns the model. Syncthis does not create another manifest, plugin standard, hosted registry, or marketplace.
- It does not silently convert away capabilities or claim native parity from a copied directory.

Exact outcomes: [product contract](app/docs/plugin-product-contract.md).
