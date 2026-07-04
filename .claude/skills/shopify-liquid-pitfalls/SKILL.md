---
name: shopify-liquid-pitfalls
description: Reference of real Shopify Liquid / Online Store 2.0 mistakes that look plausible but fail (often silently) on a live storefront. Use when building, debugging, or reviewing any Shopify theme's Liquid code, template JSON, or Admin GraphQL mutations — read BEFORE writing new Liquid to avoid live-debugging round-trips.
---

# Shopify Liquid & Theme-Architecture Pitfalls

Every item below is a real bug hit on a live storefront. Format: wrong pattern → why it fails (and whether it fails loudly or silently) → correct pattern.

**Meta-lesson (read first)**: JSON/schema validity checks do NOT catch invalid Liquid tags, objects, or filters. `{% recommendations %}`, `params`, `| pluralize` all pass any offline syntax check and only blow up (or silently no-op) on a live render. Treat the first live storefront render as a mandatory QA gate — screenshot key pages — or line-by-line audit new Liquid against this list before shipping.

## 1. Invalid `{% form %}` types

**Wrong**: `{% form 'search' %}` — renders a visible Liquid error on the live page. Form types are a fixed enum (`product`, `customer`, `contact`, `cart`, `customer_login`, `create_customer`, `recover_customer_password`, `customer_address`, `new_comment`, `activate_customer_password`, `reset_customer_password`, `guest_login`, `storefront_password`, `currency`, `localization`). There is no `search` type.

**Right**: search is a plain GET form:
```liquid
<form method="get" action="/search">
  <input type="search" name="q" value="{{ search.terms | escape }}">
</form>
```

## 2. `{% recommendations %}` is not a tag

**Wrong**: `{% recommendations %}` / assuming `recommendations` exists in arbitrary snippets. It's not a theme Liquid tag; the `recommendations` object only exists inside a section rendered via the product-recommendations endpoint (`Section Rendering API` with `?section_id=...&product_id=...`). Used elsewhere it's a live Liquid error under every product page.

**Right** (simple, no-JS alternative): same-collection lookup —
```liquid
{%- assign rec_collection = product.collections.first -%}
{% for rec_product in rec_collection.products %}
  {% if rec_product.id != product.id and rec_count < 4 %} ... {% endif %}
{% endfor %}
```
(Or implement the real recommendations endpoint pattern in a dedicated section fetched by JS.)

## 3. No `params` object — Liquid cannot read query strings

**Wrong**: `params.type`, `request.params`, etc. There is no such object; the code renders as nil, so filters/active states silently never work — no error shown.

**Right**: render all data server-side (e.g. stamp `data-product-type="{{ product.type | escape }}"` on grid cells), then filter client-side:
```js
var type = new URLSearchParams(window.location.search).get('type') || '';
```
Toggle visibility/active-pill classes in JS. Remember hidden inputs so sort forms preserve the param.

## 4. Nonexistent filters (e.g. `| pluralize`)

**Wrong**: `{{ count | pluralize: 'comment', 'comments' }}` — not in Shopify's filter set (that's Rails/Jekyll muscle memory). Live Liquid error.

**Right**: `{{ count }} comment{% if count != 1 %}s{% endif %}`. When unsure a filter exists, check Shopify's Liquid filter reference — do not assume.

## 5. `{{ }}` inside Liquid tag arguments is never interpolated

**Wrong**: `{% form 'product', product, id: 'product-form-{{ product.id }}' %}` — tag arguments are literal strings; the DOM id becomes the literal text `product-form-{{ product.id }}`. Silently breaks anything referencing the interpolated id (e.g. a `form="..."` attribute on an external submit button rendered in output context, where `{{ }}` DOES interpolate — the two never match).

**Right**:
```liquid
{% assign form_id = 'product-form-' | append: product.id %}
{% form 'product', product, id: form_id %}
```
Pass the same variable to any snippet that references the form.

## 6. `"type": "product"` settings already return the product object

**Wrong**: `{% assign p = all_products[section.settings.product] %}` — the setting is already a product object, not a handle, so indexing `all_products` returns nil and the block silently disappears whenever a product is selected.

**Right**: `{% assign p = section.settings.product %}` (same for `collection`, `page`, `article` setting types).

## 7. Template JSON never inherits schema block presets

Section schema `"presets"` (including default blocks) apply ONLY when a merchant adds the section via the theme editor's "Add section". A section instance hard-coded into `templates/*.json` gets schema `"settings"` defaults automatically, but **blocks never auto-populate** — the section renders as an empty shell (e.g. an FAQ heading with zero Q&As), with no error.

**Right**: every block-based section referenced in a template JSON must declare explicit `"blocks": {...}` and `"block_order": [...]` in that JSON. Re-check this for every new block-based section you wire into a template.

## 8. `templates/page.<handle>.json` does not create a page

A theme template file and a Shopify Page record are independent. Linking nav/footer to `/pages/about-us` with only the template in the repo yields a 404 until the Page exists in Admin.

**Right**: pair every page-backed link with an actual `pageCreate` mutation (or Admin UI creation) setting `handle`, `templateSuffix` (matching the template filename suffix), and `isPublished: true`. Same principle for blogs (`blogCreate`), collections, etc. — verify every internal link resolves to a live resource, not just a file.

## 9. `Product.seo` GraphQL gotchas

- The `seo` input is NOT merged: `productUpdate` with `seo: {title: "..."}` alone nulls any existing `description` (and vice versa). Always send both fields together.
- Setting `seo.title` identical to the product's actual title silently stores `null` (Shopify falls back to the title) — no error. Differentiate it (e.g. append a brand suffix) if you need it non-null.
- Image alt text: no `productImageUpdate` mutation anymore — use `fileUpdate(files: [{id, alt}])` against `MediaImage` IDs from `Product.media`.

## 10. Variant `<select>`s don't update the cart form by themselves

**Wrong**: option selects named `options[Size]` etc. with a hidden `<input name="id">` set once to the first variant — changing options never updates the hidden id, so multi-variant products silently always add the first variant to cart.

**Right**: emit `{{ product.variants | json }}` into a script, listen for `change` on the option selects, match selected options to a variant, and sync the hidden `id` value plus availability/price on the buy button.

## 11. External apps can revert your mutations

A mutation that returns success can be silently undone seconds later by an app that owns that data (e.g. a marketplace/dropship app like Shopify Collective re-asserting `inventoryPolicy: DENY` on supplier-synced variants). Before "fixing" inventory/pricing/availability fields, check whether an app syncs them; re-query a few seconds after mutating to confirm the change stuck. If it reverts, the fix belongs in the app's settings, not in repeated mutations.

## 12. Mobile/accessibility defaults — bake in from day one

Cheaper to include up front than to retrofit in a dedicated audit pass:

- **16px minimum font-size on all text inputs/selects/textareas** — below that, iOS Safari auto-zooms on focus. Unstyled inputs default to ~13px, so an input with no font-size is already broken.
- **~44px minimum touch targets**: hamburger, cart icon, close buttons, quantity steppers, accordion `summary` (pad the summary itself, not the wrapper), filter pills, pagination links.
- **`@media` breakpoint on every multi-column grid** the day it's written (product grids, footer columns, cart table). Cart tables should collapse to stacked cards ≤640px, not squeeze 5 columns.
- **Global `img { max-width: 100%; height: auto; }`** in the layout, plus `min-width: 0` on flex-child inputs, as an overflow guard.
- Fixed bottom bars (sticky add-to-cart): add matching `body { padding-bottom: ... }` so they don't cover content, and `env(safe-area-inset-bottom)` padding.
- `clamp()` for hero headings; forced 2-up (not `auto-fit`, which can collapse to 1-up) for phone product grids.
- Labels with `for`/`id` + `autocomplete` on contact/checkout-adjacent forms; keep small-text contrast ≥ WCAG AA.
