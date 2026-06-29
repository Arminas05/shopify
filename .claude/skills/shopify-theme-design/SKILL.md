---
name: shopify-theme-design
description: Tracks design decisions, conventions, and progress for the Effortless Kitchen Co Shopify store redesign and product catalog work. Use when asked to redesign the theme, change store look/layout, add or update products, or "what have we decided/done so far" for this store. Updated after each design or product session so future work is faster and consistent.
---

# Shopify Theme & Product Design — Effortless Kitchen Co

This repo has no theme code in it. All storefront design and product
work happens through the **Shopify MCP tools** (`mcp__Shopify__*`)
against the live store — there is nothing to build/launch/screenshot
locally. This skill is a knowledge log, not a run-skill: read it before
starting design/product work, and append to it after finishing.

## Store facts (verified via `get-shop-info`)

- Name: Effortless Kitchen Co — effortleskitchen.com
- Plan: Basic, currency USD, country Lithuania (EEST)
- Niche: no-drill / small-space kitchen organization (lazy susans,
  hanging baskets, wall hook racks)
- Price band: $17–$30 single items, $35–$90 bundles
- Vendor field on all products: "Effortless Kitchen Co"
- Recurring tag: "Effortless Pantry Reset" (campaign/collection tag —
  apply to new organization products unless told otherwise)
- SKU pattern: `EK-<PRODUCT>-<VARIANT>` (e.g. `EK-ROTATING-ORG-MATCHA-GREEN`)
- 3 bundle products exist but are ARCHIVED (Complete Kitchen Bundle $89.99,
  Storage Duo $54.99, Wall Hooks 2x $34.99) — ask before reactivating.

## Tools to use

- `mcp__Shopify__search_products` / `get-product` — research current
  catalog before proposing anything new (avoid duplicate niches/SKUs).
- `mcp__Shopify__create-product` / `update-product` — product CRUD.
- `mcp__Shopify__create-collection` / `update-collection` / `add-to-collection`
  — for storefront merchandising/grouping (closest thing to "design"
  available via these tools).
- `mcp__Shopify__graphql_query` / `graphql_mutation` — for anything
  without a dedicated tool (theme settings, metafields, pages, etc.).
  Use `graphql_schema` first to confirm field names before mutating.
- Actual visual theme editing (sections, colors, fonts, layout) is
  **not exposed via MCP tools** — it happens in Shopify Admin's theme
  editor directly. We can plan/spec it here, but not execute it
  through this session unless theme code gets pulled into the repo.

## Decision log

Append a dated entry each session. Keep it short — facts and decisions,
not narration.

- 2026-06-29: Confirmed store connection. Discussed full redesign +
  new product. User wants full research before any execution — no
  product/design changes made yet.

## Open questions / pending decisions

- Full visual redesign scope not yet defined (no theme code access
  via MCP — needs Shopify Admin or theme-pull-in-repo route).
- New product concept not yet chosen (research phase, per user).
