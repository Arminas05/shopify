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

- 2026-06-29: User requested high-end, high-conversion homepage theme.
  Chose direction: warm minimalist palette (sage/cream/wood) over
  monochrome or luxury-neutral. Drafted full page spec (hero, trust
  bar, featured collection grid, problem→solution block, social proof
  carousel, bundle upsell, FAQ accordion, sticky mobile CTA). Started
  generating hero/lifestyle imagery via Higgsfield
  (marketing_studio_image model, 16:9 hero + 4:3 lifestyle shot).
  Note: Higgsfield free plan caps at 1 concurrent job — queue
  sequentially, don't batch generate calls.

## Page spec (current draft)

Positioning: shift from "budget organizer" to "premium effortless
home" via photography/whitespace, not price changes.

1. Hero — full-bleed lifestyle photo, minimal headline, single CTA.
2. Trust bar — shipping / guarantee / customer count icons.
3. Featured collection grid — 3-4 hero products, large photography.
4. Problem → solution story block (clutter vs organized) — highest
   expected conversion lift for this niche.
5. Social proof carousel — photo reviews + star ratings.
6. Bundle upsell — reactivate one archived bundle as "The Complete
   Reset" with savings badge.
7. FAQ accordion — shipping, materials, guarantee.
8. Sticky add-to-cart bar on mobile product pages.

Execution path: this is a spec + asset package, not a live deploy —
no MCP tool can edit theme sections/layout. Hand off to Shopify Admin
theme editor, or pull theme code into repo for code-based execution.

## Generated assets

- Hero (16:9, lazy susan/marble counter): https://d8j0ntlcm91z4.cloudfront.net/user_3AqA1GU6383BM2f5IC8qOQYGpC0/hf_20260629_140427_385a4420-e1f0-4888-954d-dc0e8923e1f3.png
- Lifestyle (4:3, hanging basket/linens): https://d8j0ntlcm91z4.cloudfront.net/user_3AqA1GU6383BM2f5IC8qOQYGpC0/hf_20260629_140814_0a5f0688-117f-4a4c-b338-7ac0ffe1c28b.png

## Open questions / pending decisions

- Full visual redesign scope not yet defined (no theme code access
  via MCP — needs Shopify Admin or theme-pull-in-repo route).
- New product concept not yet chosen (research phase, per user).
- Which archived bundle (if any) to reactivate for the upsell section.
