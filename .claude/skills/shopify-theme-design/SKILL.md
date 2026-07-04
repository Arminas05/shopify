---
name: shopify-theme-design
description: Tracks design decisions, conventions, and progress for the Effortless Kitchen Co Shopify store redesign and product catalog work. Use when asked to redesign the theme, change store look/layout, add or update products, or "what have we decided/done so far" for this store. Updated after each design or product session so future work is faster and consistent.
---

# Shopify Theme & Product Design — Effortless Kitchen Co

This repo now contains real Shopify Online Store 2.0 theme code
(`layout/`, `sections/`, `templates/`, `snippets/`, `config/`) for the
high-conversion homepage redesign, in addition to using **Shopify MCP
tools** (`mcp__Shopify__*`) for product/collection management against
the live store. This skill is a knowledge log: read it before starting
design/product work, and append to it after finishing.

To go live: connect this GitHub repo as a theme in Shopify Admin
(Online Store → Themes → Add theme → Connect from GitHub), or use
Shopify CLI (`shopify theme push`) pointed at this repo.

## Store facts (verified via `get-shop-info`)

- Name: Effortless Kitchen Co — effortleskitchen.com
- Plan: Basic, currency EUR, country Lithuania
- **PIVOTED (as of 2026-07-01): store niche is now self-care/spa**, not
  kitchen organization. All 46 active products are vendor "Spa4You" —
  candles, body scrubs/buffer sponges, lip balms/scrubs, bath bombs,
  body butter/lotion, clay masks, pillow mist, bubble bath. Price band
  roughly EUR 3.95–20.95 (3.1–3.5x margin, fixed in a prior session).
- Tags on Spa4You products: "Shopify Collective", "Spa4You".
- Historical/legacy facts below (kitchen-organization era) are kept for
  reference but no longer describe the live catalog.
- ~~Niche: no-drill / small-space kitchen organization (lazy susans,
  hanging baskets, wall hook racks)~~ — superseded by spa pivot above.
- ~~Price band: $17–$30 single items, $35–$90 bundles~~ — superseded.
- ~~Vendor field on all products: "Effortless Kitchen Co"~~ — superseded,
  now "Spa4You".
- ~~Recurring tag: "Effortless Pantry Reset"~~ — superseded.
- ~~SKU pattern: `EK-<PRODUCT>-<VARIANT>`~~ — Spa4You SKUs instead follow
  a `P<CODE><NN>` pattern (e.g. `PVANHON04`).
- 3 bundle products exist but are ARCHIVED (Complete Kitchen Bundle $89.99,
  Storage Duo $54.99, Wall Hooks 2x $34.99) — ask before reactivating.
  (These predate the spa pivot; may no longer be relevant.)

## Spa4You catalog taxonomy (productType, set 2026-07-01)

All 46 products previously had empty `productType`. Assigned this
8-value taxonomy via `graphql_mutation` (`productUpdate`, batched with
aliases, since the `update-product` built-in tool has no productType
field):

- Candles (10) — tin/glass/piped candles
- Body Scrubs (23) — buffer sponges + loose scrub jars
- Lip Care (5) — balms/scrubs/treatments
- Body Butter & Lotion (3)
- Bath Bombs (2)
- Face Masks (1)
- Pillow & Room Mist (1)
- Bubble Bath (1)

Reuse this taxonomy for any new Spa4You products instead of inventing
new categories.

## SEO fields (Product.seo) — gotchas learned 2026-07-01

- `Product.seo { title description }` were null on all 46 products;
  filled via `productUpdate(product: {id, seo: {title, description}})`.
- **Gotcha 1**: if `seo.title` is set to a string identical to the
  product's actual `title`, Shopify silently stores `null` for it
  (falls back to using the title) — no error returned. If you want a
  literal non-null SEO title, differentiate it (e.g. append
  `" | Spa4You"`) rather than repeating the title verbatim.
- **Gotcha 2**: the `seo` input object is NOT merged — passing
  `seo: {title: "..."}` alone will null out any previously-set
  `description` (and vice versa). Always pass both `title` and
  `description` together in the same mutation.
- No dedicated `productImageUpdate`/`productSetImageAlt` mutation
  exists anymore; image alt text is set via `fileUpdate(files: [{id,
  alt}])` against `MediaImage` IDs (found via `Product.media`).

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

- 2026-07-01: Store confirmed pivoted to self-care/spa niche, vendor
  "Spa4You", 46 active products, EUR. Titles/descriptions and pricing
  already fixed in a prior session (not touched this session). Did an
  SEO/metadata cleanup pass: (1) assigned `productType` to all 46
  products using an 8-value taxonomy (see below) — previously all
  empty; (2) set `seo.title`/`seo.description` on all 46 products via
  `productUpdate` GraphQL mutation — previously all null; discovered
  two gotchas along the way (SEO title silently nulls if identical to
  product title; `seo` input isn't merged, must pass title+description
  together every time); (3) spot-checked 6 products (8 images) for
  missing image alt text — all were empty, fixed via `fileUpdate`
  mutation on `MediaImage` IDs. Did not touch price, title wording,
  description content, tags, or vendor.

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

## Theme code (built this session)

Built as a full Online Store 2.0 theme so it can be connected directly
via Shopify's GitHub theme integration:

- `layout/theme.liquid` — base layout, CSS variables for the sage/cream/wood/charcoal palette
- `sections/hero-banner.liquid` — full-bleed hero, defaults to generated hero image
- `sections/trust-bar.liquid` — shipping/guarantee/social-count icons (block-based)
- `sections/featured-collection.liquid` — product grid, pick a collection in theme editor
- `sections/problem-solution.liquid` — story block, defaults to generated lifestyle image
- `sections/social-proof.liquid` — review cards (block-based, 3 sample reviews seeded)
- `sections/bundle-upsell.liquid` — "The Complete Reset" banner, pick a product/bundle in theme editor
- `sections/faq-accordion.liquid` — block-based FAQ (3 sample Qs seeded)
- `snippets/sticky-add-to-cart.liquid` — mobile sticky CTA, render manually in a product template
- `templates/index.json` — assembles all sections above into the homepage
- `config/settings_schema.json` — theme info + color settings

All section settings are editable in Shopify's theme editor after
connecting — images, copy, collection/product pickers are exposed via
schema, not hardcoded (defaults point at the Higgsfield-generated URLs
above until real photography/images are uploaded).

## Open questions / pending decisions

- Theme not yet connected/published in Shopify Admin — user to connect
  via GitHub integration or Shopify CLI.
- `featured_collection` section needs a real collection selected in
  the theme editor (no default collection set).
- `bundle_upsell` section needs a product selected (suggest reactivating
  one of the archived bundles — ask before reactivating).
- Sticky add-to-cart snippet not yet wired into a product template
  (needs `{% render 'sticky-add-to-cart', product: product %}` added
  to whichever product template is in use).
- New product concept not yet chosen (research phase, per user).
- Legal policy pages (Settings → Policies) still blocked on real
  business address + support email — do not invent these, ask the
  merchant. Repo drafts (`legal/*.md`) also have a company-name
  mismatch ("Effortless Co" vs live "Effortless Kitchen Co") to
  reconcile before publishing.
- Shipping zone gap: shop `shipsToCountries` lists ~160 countries but
  the "General profile" delivery profile only has rate zones for ~29.
  NOT necessarily broken in practice — a separate "Shopify Collective"
  delivery profile (which the Spa4You products actually use) has its
  own catch-all "International" zone (null country code = rest of
  world), so Collective products likely have real coverage. Re-verify
  with a live test-checkout to a non-EU/non-US/non-CA address before
  assuming this is fine; don't just narrow `shipsToCountries` blindly
  since that could cut off countries the Collective zone already covers.

## CRITICAL — do not "fix" inventoryPolicy via direct mutation (2026-07-01)

Spa4You/Collective variants show `inventoryPolicy: DENY` with
`inventoryQuantity: 0` on ~40/46 products, making them
`availableForSale: false` (blocked from checkout). This LOOKS like a
bug but **is actively enforced by the Shopify Collective app**: setting
`inventoryPolicy: CONTINUE` via `productVariantsBulkUpdate` appears to
succeed, but reverts back to `DENY` within seconds (verified twice,
independent of any other concurrent tool calls) — Collective is
almost certainly syncing its own stock truth back onto the listing to
prevent the store from overselling supplier stock it doesn't actually
have. **Do not spend time re-running this mutation** — it will not
hold. Instead: (a) check Shopify Collective app's own settings/support
for an "allow overselling" toggle if oversell is truly wanted, or (b)
treat the 0-quantity count as literal (products restock as the
Spa4You supplier updates real stock) and consider it a supplier
inventory-availability signal, not a store misconfiguration.

## Store cleanup done (2026-07-01)

- Archived the 3 stale kitchen-organization products (GIDs
  15407013265748, 15407013200212, 15407013167444) — previously
  UNLISTED only, a permission bug had blocked full archiving earlier.
- Deleted "Kitchen Organization" collection (711795507540) and
  "Bundle Deals — Save Up To 25%" collection (711921369428) — both
  empty/dead, unreferenced anywhere in theme code (verified via grep).
- Left "Home page" / `frontpage` collection (711771881812) alone —
  it's Shopify's built-in default collection; not referenced by this
  theme but didn't seem worth the risk of deleting a built-in handle.
  It still contains the 3 now-archived kitchen products; harmless
  (archived = invisible) but could be emptied/repopulated later.
- Old discount code `PANTRYRESET20` (kitchen-niche, 20% off) had
  already EXPIRED naturally — no action needed. Created new
  `WELCOME10` (10% off, one per customer, no expiry, all
  products/customers) as the store's first-order welcome code.

## Growth playbook (researched 2026-07-01, not yet executed)

For launching paid acquisition on this catalog (46 SKUs, EUR
3.95–20.95, Collective-fulfilled, solo operator, small budget
€10-30/day). Full reasoning in session — key calls:

1. **Ad channel**: Lead with TikTok organic → Spark Ads on proven
   posts; add Meta only for retargeting once pixel data exists. Don't
   split a small budget across both channels at once.
2. **Creative**: Founder-led/UGC-style phone video beats studio shots
   for this category right now — order a few hero SKUs to yourself,
   film unboxing/texture/GRWM content.
3. **Klaviyo flows**: Welcome Series + Abandoned Cart first (week 1),
   Post-Purchase (review request/cross-sell) second (week 2-3).
4. **Reviews app**: Judge.me free tier over Loox (no free tier) at
   this stage.
5. **AOV lift — do this BEFORE spending on ads**: set the free-shipping
   threshold at ~130-150% of current AOV (progress-bar effect during
   cart-building beats bundling or post-purchase upsell for this kind
   of low-unit-price catalog). Layer bundling/upsell in after, not
   instead.

Sequencing: free-shipping threshold + Judge.me this week → Klaviyo
flows within 2 weeks → organic TikTok content immediately (no spend)
→ Spark Ads once organic + pixel data exist → Meta retargeting after
that.

- 2026-07-01: Executed the #1 growth-playbook item in code —
  `sections/main-cart.liquid` (cart page) rebuilt with: a €35
  free-shipping progress bar above the item table (sage fill,
  celebratory state at/over threshold), trust badges (30-Day Guarantee /
  Natural Ingredients / Secure Checkout) above the Checkout button, a
  proper -/input/+ quantity stepper (still posts `updates[key]`), a
  Remove button per line item (submits qty 0 via the same `updates[]`
  field), and a warmer empty-cart state linking to
  `/collections/self-care-essentials`. Only this file touched; no
  other sections/templates modified.

- 2026-07-01: Built site-wide chrome (previously zero header/footer/nav
  — every template rendered in isolation). Added
  `sections/header.liquid` (sticky, text logo via schema setting
  defaulting to shop name, hardcoded nav Home/Shop→
  `/collections/self-care-essentials`/About Us/Contact, cart icon with
  live `data-ek-cart-count` bubble, CSS+vanilla-JS mobile hamburger;
  also renders `{% render 'cart-drawer' %}` here so it's included
  exactly once site-wide), `sections/footer.liquid` (4-col grid: brand
  blurb + social icon links via schema `url` settings — all blank,
  need real URLs; quick links; policy links each guarded with
  `{% if shop.X_policy %}` since none are published yet; newsletter
  signup via `{% form 'customer' %}` tagging subscribers `newsletter`;
  compact text-based trust badges row), and
  `snippets/cart-drawer.liquid` (off-canvas drawer, CSS transform
  transition, Ajax Cart API via fetch — `/cart.js`, `/cart/add.js`,
  `/cart/change.js`, no page reload; prominent free-shipping progress
  bar at the €35 threshold per the growth playbook; a site-wide
  `submit` listener intercepts any `form[action^="/cart/add"]` so
  product forms get Ajax add-to-cart automatically). Wired into
  `layout/theme.liquid` via `{% section 'header' %}` /
  `{% section 'footer' %}` around `content_for_layout` — existing CSS
  variable `<style>` block left untouched, new component styles live
  inline in the section/snippet files.

  Follow-up needed: real logo image (currently text-only), real social
  media URLs (all 4 footer settings blank), an actual `/pages/faq` page
  (footer links to it, may not exist), and Settings → Policies still
  need publishing for the footer policy links to render (blocked on
  real business address/support email per earlier note).

- 2026-07-04: User connected the theme live and caught a real bug via
  screenshot: `sections/404.liquid` used `{% form 'search' %}` — not a
  valid Shopify form type (`search` isn't in the valid-types list) —
  causing a visible Liquid error on the live 404 page. Fixed by using
  a plain `<form method="get" action="/search">` instead (matches the
  pattern already used correctly in `sections/main-search.liquid`).
  This prompted a full read-only Liquid audit across the repo, which
  found two more real bugs (now fixed):
  - `sections/bundle-upsell.liquid`: `all_products[section.settings.product]`
    was wrong — a schema `"type": "product"` setting already returns
    the full product object, so indexing `all_products` with it always
    returned nil, silently hiding the bundle price/CTA whenever a
    product was picked. Fixed: `{% assign p = section.settings.product %}`.
  - `sections/main-product.liquid`: `{% form ..., id: 'product-form-{{ product.id }}' %}`
    — Liquid tag string arguments aren't re-interpolated, so the form's
    real DOM id was the literal string with unparsed `{{ }}` in it,
    breaking `snippets/sticky-add-to-cart.liquid`'s `form="product-form-{{ product.id }}"`
    reference (correctly interpolated there since it's in output
    context, but pointing at a form id that never actually existed) —
    the sticky mobile "Add to Cart" button silently did nothing. Fixed
    by `{% assign ek_form_id = 'product-form-' | append: product.id %}`
    then using `ek_form_id` in both the form tag and passing it to the
    sticky snippet.
  **Lesson for future sessions**: this theme was never rendered against
  a live Shopify storefront before this point — treat any first live
  connection as a real QA gate, not a formality; a JSON/schema-validity
  check (which we did do) does NOT catch invalid Liquid tag arguments
  or wrong object/filter usage, only a live render or careful manual
  read does.

- 2026-07-04: Also fixed — FAQ accordion was rendering as an empty
  heading with zero Q&A items on the live homepage/product/FAQ pages
  (user screenshot). Root cause: `templates/index.json`,
  `templates/product.json`, `templates/page.faq.json` all referenced
  `"faq": { "type": "faq-accordion" }` with no `"blocks"` — Shopify's
  section-schema `"presets"` (which do define default blocks) only
  apply when a merchant adds a fresh section via the theme editor's
  "Add section" button; they do NOT auto-populate blocks for a section
  instance already hard-coded into a template JSON file. Fixed by
  explicitly adding the same 4 Q&A blocks (ingredients, returns,
  shipping, gifting) to all 3 templates' `faq` section instance, plus
  2 extra (international shipping, damaged order) on the dedicated FAQ
  page. **Lesson**: any block-based section (`trust-bar`,
  `social-proof`, `faq-accordion`) referenced in a template JSON MUST
  have explicit `"blocks"`/`"block_order"` in that template — schema
  `"settings"` defaults DO apply automatically without being restated,
  but block instances never do. Double-check this pattern for any new
  block-based section added to a template in the future.

- 2026-07-04: Built remaining site infrastructure via 5 parallel
  agents: (1) About Us rebuilt — CSS-only gradient hero fallback for
  when no photo is uploaded yet, fixed a hardcoded `alt=""` bug, added
  a pull-quote + 3-item values row; (2) full blog system —
  `sections/main-blog.liquid`/`templates/blog.json` (listing, tag
  filter, pagination), `sections/main-article.liquid`/`templates/article.json`
  (post page, merchant-pickable related-product blocks, comment form
  guarded by `blog.comments_enabled?`), `snippets/article-card.liquid`,
  a "Blog" nav link in the header pointing at `/blogs/news` (default
  Shopify blog handle — flag if the merchant renames the blog), and a
  standalone `snippets/related-articles.liquid` (now wired into
  `sections/main-product.liquid` below the cross-sell block, no-ops
  safely if the blog has zero posts yet); (3) JSON-LD structured data —
  site-wide `Organization`/`WebSite`+`SearchAction` in `layout/theme.liquid`
  (also added the missing `<meta name="description">` tag using
  `page_description`), `Product` schema on the product page,
  `BreadcrumbList` on the collection page, `FAQPage` on the FAQ
  accordion — all using `| json` for safe Liquid-to-JSON escaping;
  (4) GEO — added root-level `llms.txt` summarizing the store for AI
  answer engines; reviewed FAQ/product-accordion copy for direct-answer
  structure (already fine, no changes needed); (5) organic marketing
  plan researched (not yet executed) — see below.

## Organic marketing / SEO content plan (researched 2026-07-04, not yet executed)

10 blog post topics picked for realistic rankability on a brand-new
domain (long-tail, buyer-intent-adjacent, "how to/does X work/X vs Y/
under €N" patterns — NOT generic head terms): self-care gifts under
€20, how to use a body buffer sponge, bath bomb vs body butter for dry
skin, clay mask frequency, does pillow mist help sleep, gift box ideas
under €25, lip balm ingredients to avoid, candle burn-time breakdown,
body scrub vs buffer sponge, a 20-minute self-care Sunday routine. Each
should internally link to 1-2 specific products + the main collection
in the first ~150 words, not just a footer CTA.

Internal linking structure: blog post → 1-2 products + collection;
product page → 1 related blog post (`snippets/related-articles.liquid`,
now wired in); collection page → 2-3 top posts (not yet built); About
page → 2 posts; FAQ ↔ posts cross-link for depth. Hub-and-spoke: every
post also links to one other post so nothing is orphaned.

Voice/wording rules for future blog copy: open with a 2-3 sentence
direct answer to the title's question (no throat-clearing); short
sentences (12-18 words avg); first-person "we", concrete specifics
(burn times, scent notes, texture) over generic adjectives; no listicle
padding; banned phrases — "in today's fast-paced world", "unlock",
"elevate your routine", "game-changer", fake urgency. Headings phrased
as the actual question (helps both snippet ranking and GEO extraction).

GEO tactics beyond the FAQPage/llms.txt already shipped: lead every
post's first 40-60 words with a standalone, quotable direct answer;
publish genuinely original specifics (exact burn times, ingredient
sourcing/region, shelf life) that generic competitor content lacks;
keep brand voice/facts consistent across About/blog/FAQ so AI engines
cross-reference favorably.

Realistic timeline (brand-new domain, no backlinks): indexation in
weeks 1-4; first long-tail rankings (page 2-3) months 2-4; some reach
page 1 by months 4-8 (AI-engine citations can land faster than blue-
link rankings since GEO doesn't need domain authority the same way);
organic becomes a meaningful-but-secondary channel by months 8-12+.
Don't expect organic to replace TikTok/Meta as primary acquisition in
year one.

**Not yet done**: no actual blog posts have been written/published yet
(only the template infrastructure exists) — next session should draft
and publish the first 2-3 posts from the topic list above via
`mcp__Shopify__graphql_mutation` (`articleCreate` — check schema first,
no dedicated MCP tool exists for this) once a blog exists (`blogCreate`
if `blogs.news` doesn't already exist by default).

## Blog content — IMPORTANT finding + first posts published (2026-07-04)

`blogs.news` (the default blog, id `gid://shopify/Blog/126421696852`)
already contains **27 published articles, all leftover kitchen-
organization content**, dated every 2-3 days from 2026-05-09 through
2026-07-03 (the day before this session) — this cadence strongly
suggests an auto-blogging app/subscription is (or was, very recently)
still actively posting old-niche content on a schedule. **Do not
assume this is empty** — check article count before writing about "no
posts yet." User explicitly said to KEEP the existing kitchen posts
(don't unpublish/delete) and just add new self-care content alongside
them going forward — respect that; do not revisit removing them
without being asked again. If new unwanted kitchen-topic posts keep
appearing on their own, that confirms an active app is still running —
worth checking Settings → Apps for an auto-blog/content-generator app
still configured for the old niche.

Published the first 3 self-care posts per the plan above (real
products/prices, working internal links to `/products/<handle>` +
`/collections/self-care-essentials`, `author: "Effortless Kitchen Co"`,
tagged, `isPublished: true`):
- "5 Self-Care Gifts Under €20" (handle `5-self-care-gifts-under-20`)
- "How to Use a Body Buffer Sponge (And Why It Beats a Loofah)"
  (handle `how-to-use-a-body-buffer-sponge-and-why-it-beats-a-loofah`)
- "Lip Balm Ingredients to Avoid (And What We Use Instead)"
  (handle `lip-balm-ingredients-to-avoid-and-what-we-use-instead`)

Remaining topics from the original 10 still to write: bath bomb vs
body butter for dry skin, clay mask frequency, does pillow mist help
sleep, gift box ideas under €25, candle burn-time breakdown, body
scrub vs buffer sponge, a 20-minute self-care Sunday routine.

- 2026-07-04 (trust & connection audit, full theme pass): Re-verified all
  previously-logged fixes still in place (404 search form, bundle-upsell
  product lookup, product-form id, FAQ template blocks). New REAL Liquid
  bugs found and fixed:
  - `snippets/product-recommendations.liquid` used `{% recommendations %}`
    — not a valid theme Liquid tag (the recommendations object only exists
    in sections rendered via the recommendations endpoint) → live Liquid
    error below every product page. Rewritten as an honest same-collection
    "You Might Also Like" (first collection, excludes current product,
    max 4).
  - `sections/main-collection.liquid` used a nonexistent `params` object
    (4 places) — theme Liquid cannot read query strings, so the type
    filter pills silently never filtered and "All" was never marked
    active correctly. Replaced with client-side JS filtering
    (URLSearchParams + `data-ek-product-type` on grid cells, active-pill
    toggle, empty-state, sort form preserves ?type=).
  - `sections/main-article.liquid` used `| pluralize` — not a Shopify
    filter → would render a Liquid error in the comments heading.
    Replaced with an `{% if != 1 %}s{% endif %}`.
  - `sections/main-product.liquid`: variant option selects were named
    `options[...]` but never updated the hidden `id` input → multi-variant
    products always added the first variant. Added JS variant matcher
    (`product.variants | json`) that syncs id, availability, and button
    price on select change.
  Trust/honesty fixes: replaced fabricated "Loved by Thousands" trust-bar
  item with "🔒 Secure Checkout" (index.json, product.json, trust-bar
  preset); FAQ "gift note at checkout" claim (feature doesn't exist)
  reworded honestly; EU 14-day right of withdrawal now mentioned in FAQ
  return answer (all 3 templates + preset), product-page trust block, and
  guarantee accordion default; cart drawer got a secure-checkout/guarantee
  micro-line under the Checkout button; faq-accordion block schema
  defaults were still kitchen-era ("damage my cabinets") — updated to spa
  copy. A11y/polish: contact form inputs now have proper label[for]/id +
  autocomplete; problem-solution image alt now falls back to the heading;
  low-contrast small text lifted (#9a9186→#7d766c, #777/#888/#999→#6b6b63)
  across article/blog/cart/product/social-proof. Reviews metafield block
  on the product page confirmed to degrade gracefully (guarded, no fake
  stars — Judge.me still not installed). All template JSON + section
  schemas re-validated.
  Still blocked on merchant: real business address/phone + support email
  (policies), real founder/team bio + photography (About, hero,
  problem-solution still use Higgsfield CDN fallbacks), social URLs,
  logo image.

- 2026-07-04: Created the missing `/pages/faq` page live via
  `pageCreate` (title "FAQ", handle `faq`, `templateSuffix: "faq"` so
  it picks up `templates/page.faq.json`, `isPublished: true`) — the
  footer's "FAQ" quick link had been 404ing since no Page with that
  handle existed in Admin yet (the theme template existed, but Shopify
  pages are content records separate from theme templates — creating
  the template alone never creates the page). **Lesson**: any footer/
  nav link to `/pages/<handle>` needs the actual Page created in Admin
  (or via `pageCreate`), not just a `templates/page.<handle>.json` file
  in the repo — the two are independent and both required.
  Confirmed via query that "About Us" was ALSO missing as a live Page
  record (only "Contact" and an auto-created privacy-consent page
  existed) — meaning `/pages/about-us`, the header/footer nav target,
  was 404ing this entire time despite `sections/about-us.liquid` +
  `templates/page.about-us.json` being fully built. This was likely
  the real substance behind "About Us page needs fix" reports — not a
  code bug, the page simply never existed live. Fixed via `pageCreate`
  (title "About Us", handle `about-us`, `templateSuffix: "about-us"`,
  published). **Any future new page-backed nav/footer link MUST be
  paired with an actual `pageCreate` call — a `templates/page.<handle>.json`
  file alone never creates the routable page.**

- 2026-07-04 (mobile-responsiveness audit + fix pass, 375-414px target,
  all layout/sections/snippets reviewed): Already fine and left alone —
  every multi-column grid had a working mobile collapse (product page
  2-col→1, footer 4→2→1, collection/search grids 2/3/4-up, blog grid,
  problem-solution, pillars, related grids); header nav correctly hides
  behind the hamburger ≤768px; cart drawer already `width:min(400px,100%)`;
  hero heading already `clamp()`; sticky bar (z 20) / header (z 500) /
  drawer (z 9999) never conflict (bottom vs top vs overlay). Fixed,
  ordered by visibility: (1) main-cart.liquid table now becomes stacked
  line-item cards ≤640px (grid on `tr`, thead hidden, unit-price cell
  hidden, full-width Update/Checkout buttons) instead of a squeezed
  5-column table; added `ek-cart__price-cell/qty-cell/total-cell` classes
  to the tds for this. (2) Touch targets to ~44px: hamburger + header
  cart icon (were ~34px), cart-drawer close (was bare 28px glyph) and
  its 24px qty buttons →38px, product/cart qty steppers →44px tall, FAQ
  `summary` padding moved onto the summary itself (tap area was one text
  line), collection filter pills / blog tag pills / pagination links
  enlarged on mobile. (3) iOS focus auto-zoom guard: all text inputs
  <16px raised to 16px (contact form had NO font-size at all → ~13px
  browser default; footer newsletter, 404 + search inputs, comment
  fields, qty inputs). (4) sticky-add-to-cart: added
  `body{padding-bottom:76px}` in its ≤768px block so the fixed bar no
  longer covers page-bottom content, `env(safe-area-inset-bottom)`
  padding (also on drawer footer), title ellipsis so long product names
  can't push the button off-screen, button →~44px tall. (5) Desktop-
  scaled padding/headings tightened ≤600px across featured-collection,
  social-proof, bundle-upsell, problem-solution, trust-bar, about-us,
  contact, 404, blog/article, page, list-collections (typ. 64px→40px,
  24px side→16px, 30-36px h→24-28px); featured-collection grid forced
  2-up on phones (auto-fit was collapsing to 1-up). (6) Global
  `img{max-width:100%}` overflow guard in theme.liquid + `min-width:0`
  on flex inputs. Only additive `@media` blocks — desktop CSS untouched.
  All section `{% schema %}` + template JSON re-validated.

- 2026-07-04: Wrote a full canonical blog strategy at
  `/home/user/shopify/marketing/blog-strategy.md` — supersedes the
  "Organic marketing / SEO content plan" section above (kept here as
  history, don't edit it further; update the new file instead). Key
  change: reframes the topic backlog around the "EU bestie pamper-gift"
  niche finding (occasion-first titles — "Exam Week Survival Kit"
  instead of generic "gift ideas") rather than generic self-care
  topics. Sets cadence at 1 post/week (not faster — thin/rushed posts
  hurt a brand-new domain's GEO/SEO more than they help), defines 4
  content pillars with a target mix, a 12-week calendar, and ties the
  blog into the TikTok funnel as a distribution loop (clip ↔ post
  cross-linking) rather than treating it as a standalone channel.
