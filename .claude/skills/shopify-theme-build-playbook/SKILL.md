---
name: shopify-theme-build-playbook
description: Process playbook and checklists for building a complete, trustworthy, conversion-focused Shopify Online Store 2.0 theme from scratch in as few live-debugging round-trips as possible. Use when starting a new Shopify theme build, planning theme work, or doing a pre-launch readiness pass on any store.
---

# Shopify Theme Build Playbook

Goal: ship a complete OS 2.0 theme in close to one shot. Every checklist item below maps to a real bug or gap hit on a previous build.

**Token efficiency rule**: read the companion `shopify-liquid-pitfalls` skill BEFORE writing any new Liquid. Front-loading known failure modes is far cheaper than the write → connect live → screenshot → debug → fix cycle; most of those failures pass offline JSON/schema validation and only surface on a live render.

## 1. Completeness inventory

A genuinely complete store needs all of these — check each off:

**Site chrome (build early, not last — templates render in isolation without it)**
- [ ] `layout/theme.liquid` — CSS variables, global resets (`img{max-width:100%}`), `<meta name="description">` using `page_description`, JSON-LD `Organization` + `WebSite`/`SearchAction`
- [ ] Header: sticky nav, mobile hamburger, cart icon with live count
- [ ] Footer: brand blurb, quick links, policy links (guard each with `{% if shop.X_policy %}`), newsletter `{% form 'customer' %}`, social links via schema settings
- [ ] Cart drawer (Ajax `/cart.js`, `/cart/add.js`, `/cart/change.js`; render exactly once site-wide, e.g. from the header)

**Commerce pages**
- [ ] Product page: gallery, variant selector with JS id-sync, quantity stepper, trust block, info accordions, cross-sell/"you might also like", sticky mobile add-to-cart, `Product` JSON-LD
- [ ] Collection page (grid, sort, filter, `BreadcrumbList` JSON-LD) + list-collections
- [ ] Search page + results
- [ ] Cart page: free-shipping progress bar, trust badges near Checkout, -/+ steppers, per-line Remove, warm empty state

**Homepage sections**: hero, trust bar, featured collection, story/problem→solution block, social proof, upsell/bundle banner, FAQ accordion.

**Content & trust pages**: About, Contact, FAQ (page + accordion section), 404 (with search), legal/policy pages (Settings → Policies — need real business info), blog system (listing + article templates, article card snippet, related-articles snippet on product pages, comment form guarded by `blog.comments_enabled?`).

**Extras**: JSON-LD across the above, `llms.txt`, `FAQPage` schema on the FAQ accordion.

## 2. Pre-flight checklist (before calling the theme "done")

Each item corresponds to a real shipped bug:

1. **Validate every JSON template and every `{% schema %}` block** parses. Necessary but NOT sufficient (see item 2).
2. **Grep all new Liquid against the pitfalls list** (`shopify-liquid-pitfalls`): invalid form types, `{% recommendations %}`, `params`, nonexistent filters, `{{ }}` inside tag arguments, `all_products[<product setting>]`.
3. **Block-based sections in template JSON have explicit `"blocks"`/`"block_order"`** — presets never auto-apply to hard-coded template instances.
4. **Every nav/footer/internal link resolves to a live resource**: `/pages/<handle>` needs an actual Page record (`pageCreate` with matching `templateSuffix`), blogs need `blogCreate` or the default `news` handle to exist, collections must exist and be populated. Template files alone route nothing.
5. **Render key pages live and screenshot them** (home, product, collection, cart, 404, FAQ) — the only reliable catch for Liquid tag/object/filter errors.
6. **Check layout at 375px width specifically**: grids collapse, cart table becomes cards, touch targets ~44px, inputs ≥16px font-size, sticky bars don't cover content.
7. **Consistency sweep of repeated numbers/claims**: a free-shipping threshold, guarantee length, or currency quoted in 4+ places (cart, drawer, trust bar, FAQ) must match everywhere. Grep for the number.
8. **Honesty scan**: no fabricated review counts, customer numbers, "since [year]", or claims about features that don't exist (e.g. "add a gift note at checkout" when no such field exists). Replace with verifiable claims (secure checkout, real return policy, statutory rights like EU 14-day withdrawal where applicable).
9. **Verify graceful degradation**: sections referencing unset settings (no collection picked, no reviews app installed, zero blog posts) must render nothing or a sane fallback, never an error or fake data.
10. **Re-query after Admin mutations** that touch inventory/availability — external sync apps can silently revert an apparently successful mutation.

## 3. Using parallel subagents

- **Split by disjoint file ownership.** Give each agent an exclusive set of sections/snippets/templates (e.g. one owns the blog system, one owns About, one owns structured data). No two agents touch the same file — avoids edit conflicts entirely.
- **First live-render QA pass should be read-only, report-first.** Have one pass (or agent) audit/screenshot and produce a bug list; dispatch fix agents afterward with clear file ownership. Auditing and fixing simultaneously across agents causes churn.
- **Batch human decisions into one clarifying-questions round.** Anything requiring real business facts — legal address, support email, founder bio, social URLs, logo, photography — gets collected into a single question list for the merchant. Never invent placeholders for legal/trust facts; mark them blocked and guard the rendering (`{% if setting != blank %}`).

## 4. Suggested build order

1. Read `shopify-liquid-pitfalls`.
2. Layout + chrome (header/footer/drawer) first.
3. Commerce pages, then homepage sections, then content pages/blog — parallelizable by file ownership.
4. Create the live resources (Pages, blog, collections) the templates depend on.
5. Pre-flight checklist (section 2), including the live-render screenshot pass.
6. One merchant question batch for real-world facts; wire answers in; ship.
