# Fix plan: "Identical anchor text for different pages" (Seobility)

Based on a crawl of the live Dutch site (80 sitemap URLs) on 2026-12-14.
22 anchor texts point to more than one URL. Each fix below is grouped by where it is made.

## 1. Theme (live theme, commit but do not publish without asking)

Repeated CTA texts. Keep the visible text and add the product name as hidden text with the
theme's existing `besjaar-ui-visually-hidden` class, e.g.
`Bekijk product<span class="besjaar-ui-visually-hidden">: {{ product.title }}</span> →`.

| Anchor text | Where (CSS class) | Pages |
|---|---|---|
| Bekijk product → | `besjaar-collection-product-card__view` | all collection pages |
| Shop nu → | `bp-model-card__link` (sections `besjaar_store_products`, `besjaar_store_sets`) | home |
| Kies opties → | `besjaar-ui-card-quick-add--link` (section `similar_products`) | product pages |
| Met slang €29,99 / Zonder slang €25,99 | `bj-pd-switch__pill` (product switcher) | product pages |
| → | `besjaar-ui-pagination` next/prev links: add hidden "Volgende pagina" / "Vorige pagina" | /blogs/gids, /blogs/news |
| Besjaar Regendouchekop XL – 30 x 20 cm... | `besjaar-ui-product-card__title`: stop truncating the title in Liquid, clamp with CSS instead | product pages (similar products) |

Header search suggestions (`popularTerms: "douchekop,douchekop met filter,10 sproeistanden,doucheslang,Besjaar"`)
link to `/search?q=…` with the texts "douchekop met filter" and "Besjaar", which also link to the
collection and the home page. Low priority: drop "Besjaar" and "douchekop met filter" from that setting,
or render the suggestions as buttons that fill the search box.

## 2. Old URLs that redirect (store content: articles, collection descriptions, pages)

| Old href | New href |
|---|---|
| /collections/showerhead | /collections/douchekoppen |
| /collections/shower-filter | /collections/douchefilters (see "vervangfilters" below) |
| /pages/contact-us | /pages/contact |
| /pages/about-us | /pages/over-ons |
| /pages/shipping-policy | /policies/shipping-policy |

Found in:

- /collections/showerhead: 21 Gids articles, 10 News articles, collections douchekop-met-filter and douchesets, page reviews
- /collections/shower-filter: Gids articles chloor-in-kraanwater-nederland, douchefilter-kosten-per-jaar,
  hoe-werkt-een-douchefilter, waterontharder-of-douchefilter; collections douchekop-met-filter, douchekoppen
- /pages/contact-us: Gids is-besjaar-betrouwbaar; News besjaar-douchekop-veelgestelde-vragen, besjaar-op-trustpilot,
  besjaar-webshop-of-bol-com, nieuw-in-de-gids-oktober-2026, wat-is-besjaar; pages reviews, track-order
- /pages/about-us: News besjaar-op-trustpilot, besjaar-webshop-of-bol-com, wat-is-besjaar
- /pages/shipping-policy: News douchekop-cadeau-sinterklaas-kerst

## 3. Same words for different targets (store content)

| Text | Where | Fix |
|---|---|---|
| "los" / "met slang" | Gids besjaar-douchekop-handleiding, model table | Name the model in each link: "Douchekop 3 standen" / "Douchekop 3 standen met slang", "Douchekop met filter" / "Douchekop met filter en slang" |
| "Besjaar Club" | Gids besjaar-douchekop-handleiding links to the blog post | Point to /pages/besjaar-club like everywhere else |
| "Welke Besjaar-douchekop past bij jou?" | Gids douchekop-kiezen, table of contents, links to `/` | Point to the in-page section anchor (or the assortiment article) |
| "Besjaar Douchekop met Slang" | Gids douchekop-kiezen (3 standen) and product besjaar-douchekop-4-sproeistanden (4 standen) | "Besjaar Douchekop 3 standen met slang" / "Besjaar douchekop 4 standen met slang" |
| "waterbesparende douchekop" | Gids wat-kost-een-douchebeurt-emmertest links to the collection | Point to /blogs/gids/waterbesparende-douchekop-hoeveel-bespaar-je |
| "Vervangfilters" | Collections douchekop-met-filter and douchekoppen link to /collections/shower-filter | Point to /products/besjaar-douchefilter, like the articles |
| "inloggen" | News besjaar-club-ledenvoordeel links to /account/login (header uses /customer_authentication/redirect) | Link the longer phrase "inloggen op besjaar.eu" |
| "douchekop met filter" | Product link in Gids douchekop-ontkalken-azijn-of-citroenzuur, douchekop-vervangen-in-5-minuten; News douche-doorspoelen-na-vakantie, douchekop-cadeau-sinterklaas-kerst; collections douchefilters, douchekop-met-filter, douchekoppen | Generic mentions → /collections/douchekop-met-filter; product mentions → text "Douchekop met filter, 10 standen" |

## Status (2026-12-14)

Done and live:

- Theme: all fixes in section 1 (hidden product name on CTA buttons, variant pills, pagination,
  search suggestions; full card titles clamped with CSS). Published.
- Content: 15 articles, collections douchekoppen / douchekop-met-filter / douchefilters, and the
  description of product besjaar-douchekop-4-sproeistanden.

Re-crawl of the 80 NL pages after the changes: 3 duplicate anchor texts left (was 22).

| Text | Why | Fix |
|---|---|---|
| "Besjaar douchekoppen" | 6 pages still link to /collections/showerhead, 7 now link to /collections/douchekoppen | Change the href in articles douchekop-kalk-5-signalen, doucheslang-kiezen, pauzeknop-douchekop-besparen, besjaar-assortiment-welke-douchekop, hond-wassen-onder-de-douche and collection douchesets |
| "Bekijk alle Besjaar douchekoppen" | 7 pages still link to /collections/showerhead, 2 now link to /collections/douchekoppen | Change the href in articles doucheafvoer-stinkt-of-loopt-traag, douchekop-hoge-waterdruk, douchekop-lage-waterdruk, douchekop-lekt-oplossen, douchekop-vervangen-huurwoning, roze-zwarte-aanslag-douche, gasprijs-omhoog-douche-besparen |
| "Welke Besjaar-douchekop past bij jou?" | Table of contents in douchekop-kiezen jumps to `#besjaar` on the same page | None needed |

Other old links that still redirect (no clashing text): /collections/showerhead in 6 more places,
/collections/shower-filter ("Besjaar douchefilters") in 4 articles, /pages/contact-us in 3 places,
/pages/refund-policy and /pages/faqs once each.
