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
- Content, round 1: 15 articles, collections douchekoppen / douchekop-met-filter / douchefilters,
  and the description of product besjaar-douchekop-4-sproeistanden (link targets and link texts).
- Content, round 2: every remaining link to an old redirecting URL in the NL content, links only:
  24 articles, collection douchesets, pages reviews and track-order.
  - /collections/showerhead -> /collections/douchekoppen
  - /collections/shower-filter -> /collections/douchefilters
  - /pages/contact-us -> /pages/contact
  - /pages/refund-policy -> /policies/refund-policy
  - /pages/faqs -> /pages/veelgestelde-vragen

Re-crawl of the 80 NL pages afterwards:

- 1 duplicate anchor text left (was 22): "Welke Besjaar-douchekop past bij jou?" in the table of contents of
  douchekop-kiezen jumps to `#besjaar` on the same page. No fix needed.
- No links to old redirecting URLs left in the NL pages.
- Visible text of every page is unchanged; only the planned hrefs differ.

Translated sites (crawl of the en/de/fr/es sitemaps, 80 pages each):

- The English menu links (/en/pages/about-us, /en/pages/contact-us, /en/pages/faqs) are the translated
  English handles and load directly (200). No change needed.
- The only redirecting internal links were in two translated texts, in every language:
  - article douchekop-cadeau-sinterklaas-kerst: /xx/pages/shipping-policy and /xx/pages/refund-policy
    (should be /xx/policies/...), plus /xx/collections/showerhead in the stored text
  - collection regendouchekoppen: the XL rain shower head links use the Dutch product handles
- Fixed with translationsRegister (body_html) in en, de, fr and es: links only, now pointing to the translated
  handles (/xx/policies/..., /xx/collections/<translated douchekoppen handle>, translated XL product handles).
- English wording of the gift article (douchekop-cadeau-sinterklaas-kerst) now matches the Dutch:
  link text "Shower head with filter" -> "Besjaar Shower Head with Filter". Live page checked.

Correction to the translated-site check above: the link script only read links written with double
quotes (`href="..."`). Links with single quotes (`href='...'`) were missed. A re-run that reads both
found 62 redirecting link URLs in 43 translated article texts (10 en, 11 de, 11 fr, 11 es). They used
Dutch handles (products, guides, collection douchekop-met-filter, pages about-us/contact-us/faqs/
reviews/zakelijk in de/fr/es) or /xx/collections/showerhead, and each 301-redirected to the
translated handle. The theme rewrites double-quoted Dutch handles to the translated ones when it
renders a page, but not single-quoted ones, which is why only those redirected.

Fixed (translationsRegister, body_html, one call per article): all 43 texts in 11 articles:
ontkalken (descale), kalk-water-droge-huid, hard-water-haar, kalkvlekken-douchewand-voorkomen,
regendouche-of-handdouche, douchekop-kalk-5-signalen, douche-woordenboek,
waterhardheid-per-provincie, besjaar-gids-in-vijf-talen, wat-is-besjaar (en/de/fr/es) and
is-besjaar-betrouwbaar (de/fr/es). Only href values changed; every link now uses the translated
handle of its target. All 62 targets were checked first and load directly (200).

English wording brought in line with the Dutch round-1 changes (done, live):

- douchekop-kiezen: "Besjaar Shower Head with Hose" -> "Besjaar Shower Head with Hose, 3 modes"
- descale article: "shower head with a filter" -> "Besjaar Shower Head with Filter"
- replace in 5 minutes: "shower head with filter" -> "Besjaar Shower Head with Filter"
- flush after holiday: "Shower Head with Filter" -> "Besjaar Shower Head with Filter"
- club benefits: "Go to [log in] on besjaar.eu" -> "Go to [log in on besjaar.eu]"
- manual: "on its own" / "with hose" (twice each) -> "3 modes, on its own", "3 modes, with hose",
  "with filter, on its own", "with filter and hose". The "Besjaar Club" link in the manual now goes
  to /en/pages/besjaar-club, as in the Dutch text.
- collections shower-heads, filter-shower-heads, shower-filters: "filtered shower head" ->
  "Besjaar Shower Head with Filter"
- product 4 spray modes: "Besjaar shower head with hose" -> "Besjaar shower head with hose, 4 modes"

In these English records the stored Dutch handles were also replaced by the English ones. The page
looks the same, because the theme already rewrote those links.

Live check afterwards (57 pages: the 44 translated pages with fixed links plus the English pages
with new wording, fetched with a cache-buster):

- None of the 62 old redirecting URLs appears on any of these pages any more.
- Every link in the page content points to a URL that loads directly (200): 241 unique link targets,
  all sitemap pages or policy pages.
- Visible text is unchanged on all link-only pages. On the English pages the only text differences are
  the planned wording changes listed above (the manual's model table now reads like the Dutch one).
- Note for later checks: a fast bulk download with `--compressed` got Shopify's "Verifying your
  connection" page instead of the real pages. Plain requests at 15 per minute worked.

Correction to the NL result above ("no links to old redirecting URLs left"): that check only looked
for the old URLs on a fixed list. A full status check of every internal NL link (88 URLs) finds two
more that redirect, in 8 NL records. Fixed on 2026-12-14 (only the link changed in each record):

- /blogs/gids/douchekop-kopen -> /blogs/gids/douchekop-kiezen: collection douchekoppen
- /blogs/gids/kalkaanslag-douchekop-verwijderen -> /blogs/gids/douchekop-ontkalken-azijn-of-citroenzuur:
  articles douche-woordenboek, douchekop-kalk-5-signalen, douchekop-kiezen,
  waterbesparende-douchekop-hoeveel-bespaar-je, waterhardheid-per-provincie,
  besjaar-gids-in-vijf-talen, gasprijs-omhoog-douche-besparen

In douchekop-kiezen the "kalkaanslag verwijderen en voorkomen" link now points to the same article as
the link just before it ("douchekop ontkalken: azijn of citroenzuur?"). Both texts describe that page.

Changing the Dutch text changes its fingerprint, so Translate & Adapt will mark the en/de/fr/es
translations of these 8 records as outdated. They are still shown as before; their links were already
fixed in the earlier rounds.

Live check: the 8 pages load (200) with neither old URL left, and both new targets load (200).

## 4. Pages competing for the same keywords (Seobility, 2026-12-14)

- /blogs/news and /blogs/news?page=2: the blog showed 12 posts per page, so the 13 News posts were
  split over 2 pages with the same H1 and description. Theme change, published on the live theme
  (sections/main-blog.liquid, snippets/seo-head.liquid):
  - 24 posts per page. News now fits on one page and page 1 no longer links to page 2. The Gids
    (36 posts) has 2 pages: 24 and 12.
  - On page 2 and later the H1 and the meta description end with the page number in the page
    language, like the title already did: "Gids – Pagina 2", "Guides – Page 2", "Ratgeber – Seite 2".
  - Live check: /blogs/news shows 13 posts with no pager; /blogs/gids?page=2 (nl, en, de) shows the
    page number in title, H1 and description; page 1 is unchanged.
  - /blogs/news?page=2 still answers 200 with an empty list (Shopify does this for any page number past
    the end). Nothing links to it any more.
  - Follow-up, published the same day (snippets/meta-tags.liquid): a blog page number past the last
    page now gets noindex,follow. The check uses the same 24 posts per page as main-blog.liquid, so the
    two must change together. Live check: /blogs/news?page=2, /en/blogs/news?page=2 and
    /blogs/gids?page=3 are noindex; /blogs/news, /blogs/gids and /blogs/gids?page=2 (nl, en) stay
    index.
- The two met-slang products: left unchanged. One has a filter and 10 modes, the other has no filter
  and 3 modes. Sharing words like "douchekop", "slang" and "standen" is normal for two versions of one
  product line, and renaming the 3-mode product away from "douchekop met slang" could lose search
  traffic.

## 5. Keywords from H1 heading not found in text (Seobility, 2026-12-14)

The audit (crawl of 2026-11-19) listed 27 pages. Already handled before this round: the descaling
article and "twee designs vergeleken" now redirect, and the Black Friday article is unpublished (404).
On the other 24 the H1 stays as it is; one sentence near the top of the text now uses the missing words.

Dutch articles (articleUpdate, only that sentence changed; checked by diffing each write against the
body read just before it):

| Article | Missing H1 words | Change |
|---|---|---|
| beste-douchekop-met-filter-vergeleken | vergeleken | "We hebben ze eerlijk vergeleken en naast elkaar gezet, ..." |
| douche-woordenboek | G½, douche-woordenboek | "In dit douche-woordenboek ... uit, van G½ tot volumestroomklasse, ..." |
| douchefilter-kosten-per-jaar | doorgerekend | "Hieronder zijn de Besjaar-filters eerlijk doorgerekend, ..." |
| douchekop-lage-waterdruk | wél, lekker, doucht | "... het meeste uit je douche haalt en wél lekker doucht." |
| douchekop-met-filter-duitsland | echt, hebt | + "Hieronder lees je wat je in Duitsland echt nodig hebt." |
| douchekop-vervangen-wanneer | vervanging, toe, levensduur, weggooien | first paragraph reworded, same facts |
| doucheslang-kiezen | uitgelegd | "... waar je op let: lengte, aansluiting en anti-draai, kort uitgelegd." |
| hoe-werkt-een-douchefilter | uitgelegd | "Hieronder staan de filtertypes uitgelegd, zonder marketingpraat." |
| hoge-druk-douchekop-wat-betekent-dat | eigenlijk | "Wat betekent 'hoge druk' dan eigenlijk?" |
| is-besjaar-betrouwbaar | betrouwbaar, ervaringen | "Twijfel je of Besjaar betrouwbaar is? ... de feiten en de ervaringen van kopers, ..." |
| regendouche-of-handdouche | past, jou | + "Hieronder lees je wat bij jou past." |
| besjaar-assortiment-welke-douchekop | jou, hele, assortiment, vergeleken | "In dit overzicht is het hele assortiment vergeleken: ... welke bij jou past." |
| douchekop-cadeau-sinterklaas-kerst | geven | "Een douchekop cadeau geven is niet het eerste waar je aan denkt, ..." |
| gasprijs-omhoog-douche-besparen | winter | "Wat betekent de stijging deze winter voor je douche, ..." |
| lage-waterdruk-in-de-douche-... | krijg, krachtigere | + "Zo krijg je weer een krachtigere waterstraal." |
| nieuw-in-de-gids-oktober-2026 | praktische | "... zeven nieuwe, praktische artikelen ..." |

Translations of these 16 articles (done 2026-12-14, live): the en, de, fr and es body_html of each
article got the same sentence change as the Dutch, using the words of the translated H1 where
natural (e.g. "shower glossary ... from G½ to flow class", "diesen Winter", "Offrir un pommeau de
douche n'est pas ...", "siete nuevos artículos prácticos"). Registered against the current Dutch
fingerprint, so none of the 16 articles has an outdated field left in any language. Each write was
diffed against the translation read just before it: every change falls inside the target sentence.
Two typos of mine were caught that way and fixed straight after: a French link text in hoge-druk
("et in bad") and the German ID.nl source URL in regendouche-of-handdouche ("met-einer").
Live check: 7 translated pages (all four languages) show the new sentences.

Links with Dutch handles in translated texts: several translated bodies store double-quoted links
with Dutch handles (e.g. /en/products/besjaar-douchekop-3-sproeistanden-..., /de/blogs/gids/
douchekop-ontkalken-azijn-of-citroenzuur). Requested directly these 301 to the translated handle,
but the theme rewrites double-quoted links when it renders, so the live pages (9 checked) contain
only translated handles. No single-quoted link in these 64 bodies uses a Dutch handle. No change
needed.

Theme (committed and published on the live theme):

- Homepage hero subtitle, 5 languages: NL in templates/index.json (text_nl), en/de/fr/es in
  sections/besjaar-wow-hero.liquid. Each now ends with the H1 words, e.g. NL "... met of zonder filter
  en slang: comfortabel onder de douche, zuinig met water en energie."
- Over ons (locales/nl.json, about lead): + "Eén collectie, één duidelijkere keuze." Both spellings of
  "één" are in the text, so it matches however the H1's "Eén" is lowercased.
- Besjaar Club (sections/besjaar-club-program.liquid, NL t_intro_both and t_intro_r): "... voordeel bij
  elke set vervangfilters: een ledenprijs met [R]% korting, ..."
- Zakelijk (sections/besjaar-b2b.liquid, NL t_intro): "Vraag een offerte aan voor grotere aantallen
  douchekoppen, filters of complete sets."

Live check: all 24 pages load (200), and every H1 word (stopwords aside) now appears in the page's
main text, both as whole hyphenated words and as their parts.

Theme texts in en/de/fr/es (committed 2026-12-14 as version 6cb4538, published the same day).
H1 words missing on the live translated pages before the change: Club en "savings", de "sparen,
jedem", es "ahorra" (fr none); Zakelijk en "larger", de "größeren", fr/es "grandes"; Over ons en
"way, choose" (de/fr/es use the page title "Über uns" etc. as H1).

- Club (sections/besjaar-club-program.liquid, t_intro_both and t_intro_r): en "... and savings on
  every set of replacement filters: a member price with [R]% off ..."; de "... und kannst bei
  jedem Set Ersatzfilter sparen: ein Mitgliederpreis mit [R] % Rabatt ..."; es "..., y cada juego
  de filtros de recambio te ahorra dinero: un precio de miembro con un [R] % ...". fr unchanged.
- Zakelijk (sections/besjaar-b2b.liquid, t_intro): en "Request a quote for larger quantities of
  showerheads, ..."; de "... komplette Sets in größeren Stückzahlen an."; fr "Demandez un devis pour
  de plus grandes quantités de pommeaux, ..."; es "... conjuntos completos en grandes cantidades."
- Over ons (locales/*.json, about.lead), mirroring "Eén collectie, één duidelijkere keuze.":
  en "One range, a clearer way to choose."; de "Ein Sortiment, der klarere Weg zur Auswahl.";
  fr "Une seule gamme, une façon plus claire de choisir."; es "Una sola gama, una forma más clara
  de elegir."

All four locale files still parse (jq --jsonc).

Live check after publishing (12 pages: Over ons, Club and Zakelijk in en/de/fr/es, cache-buster):
all load (200). Club and Zakelijk show the new sentences in every language and have no H1 word
missing from the main text any more; the same goes for the English Over ons page. The de/fr/es
Over ons pages (/de/pages/ueber-uns, /fr/pages/a-propos, /es/pages/sobre-nosotros) do not use the
theme's about section: they show the page's own translated content under the H1 "Über uns",
"À propos de nous", "Sobre nosotros". So the new about.lead lines are stored but not shown there.
On those pages "über" and "propos" appear only outside the main text (navigation).

## 6. Keywords from page title not found in text (Seobility, crawl 2026-11-19)

12 URLs, 10 distinct texts (blog page 2 shares the page-1 intro). Titles were left unchanged; each
page got the missing title words in one sentence near the top. Done 2026-12-15.

Report URL /pages/contact-us redirects to /pages/contact, /collections/showerhead to
/collections/douchekoppen; the changes are on the target pages.

Theme (committed as version 67c7871, published 2026-12-15):
- Gids + page 2 (locales/nl.json, Gids intro): "Praktische, eerlijke gidsen en advies van Besjaar ..."
- Nieuws + page 2 (sections/main-blog.liquid, blog_intro_override): "Douchetips en productnieuws van
  Besjaar: ..." (was "nieuws")
- Zakelijk (sections/besjaar-b2b.liquid, NL t_intro): "Besjaar levert B2B aan retailers,
  installateurs, ..." (was "Voor retailers, ...")
- /de homepage (sections/besjaar-wow-hero.liquid, de v_text): "Wassersparende Duschköpfe mit hohem
  Druck und 3 oder 10 Strahlarten, ..."

Store content (Admin API; each diffed against the text read just before, only the one sentence changed):
- Page contact: "Voor productadvies of vragen aan de klantenservice kunt u gerust contact met ons
  opnemen via het contactformulier."
- Page reviews: "... waar die reviews en ervaringen vandaan komen ..." (was "beoordelingen")
- Collection douchekoppen: "Een nieuwe douchekop kopen? Besjaar douchekoppen zijn waterbesparend en
  geven toch een volle, krachtige straal ..."
- Collection douchesets: "Besjaar heeft twee regendouchesets, in chroom en in mat zwart."
- Product besjaar-design-doucheset-mat-zwart: "... onze meest futuristische douche: een zwarte
  regendoucheset met drukknoppen."
- Article hond-wassen-onder-de-douche: "Hieronder staat het stappenplan, met de ..." (was "Besjaar
  zet de stappen op een rij")

Live check (12 URLs, cache-buster, no challenge pages): all 200; no title word missing from the main
text on any of them. The H1 check gives the same result as before the change (nothing new missing).

Translations (2026-12-15): the en/de/fr/es body translations of the 6 store records were updated
(24 writes, no userErrors). In each, only the matching sentence changed (diffed against the read just
before), worded after each page's own translated SEO title, e.g. contact en "For product advice or
questions for customer support, ...", reviews de "woher diese Bewertungen und Erfahrungen stammen",
douchekoppen fr "Envie d'acheter un nouveau pommeau de douche ? ... permettent une économie d'eau",
product es "...: una columna de ducha efecto lluvia negra con pulsadores", article en "Below is the
step-by-step guide, ...". The en/de/fr/es douchekoppen texts are shorter than the Dutch (no table or
type/choice sections); only their first sentence was changed. Afterwards no translation of the 6
records is outdated, and all 24 translated pages (200, no challenge page) show the new sentence.

## 7. Problems with external links (Seobility, 2026-12-15)

12 problems in the report. Each flagged link was opened and checked before deciding; fixes were
approved on 2026-12-15. No theme change and no publish: all links are in article texts.

| # | Flagged link | Problem | Fix |
|---|---|---|---|
| 1 | Milieu Centraal kluswijzer waterbesparende douchekop (pdf) | moved | new address `milieu-centraal.files.prepr.io/4rf2b29xt6q1/kluswijzer-waterbesparende-douchekop.pdf` (same pdf) |
| 2 | Nidda Härtebereich des Trinkwassers 2024 (pdf) | 404 | 2025 version of the same notice (same hardness classes) |
| 3 | pidpa.be/node/1655 | redirect | final address `pidpa.be/ons-aanbod/drinkwater/kwaliteit-uit-de-kraan` |
| 4 | KWR, Hofman-Caris (pdf) | no response | same article on renovatietotaal.nl (2021-11-18, "Het drinkwater is al zacht, moet het nog zachter?"): 70 kg salt, 46 mg sodium, magnetic devices unproven |
| 5 | hansgrohe Onderhoud_en_reiniging.pdf | 404 | hansgrohe cleaning guide `assets.hansgrohe.com/celum/web/cleaning-guide-en.pdf`; soak time corrected to "ongeveer vijf tot tien minuten" (the guide's wording) |
| 6 | Wohnglück (descaling) | 410 | Kassa (BNNVARA) "Zwakke waterstraal tijdens het douchen? Zo maak je de douchekop kalkvrij"; vinegar advice changed to always diluted, 1 part vinegar to 3 parts water (was "puur of 1-op-1", 2 places) |
| 7 | Farys hardness pdf (651) | 404, site blocks checks | link removed. Belgium article: the 5-class table is attributed to the Flemish water companies, the softener advice to Pidpa only. Glossary: Callmepower (`callmepower.be/nl/water/kwaliteit/hardheid`) replaces Farys |
| 8 | WAF Schutzchlorung (pdf) | 404, no replacement | removed from the sources; the general sentence stays |
| 9 | Topsector Energie (pdf) | moved behind a bot check | removed from the sources; the legionella advice is already sourced by GGD/RIVM |
| 10 | Veolia "Calcaire chlore" (pdf) | document gone | dead link removed, text kept (Veolia's site blocks checks, so no unread replacement was linked) |
| 11–12 | bol.com (home, product pages, comparison article) | 403 | no change: bol.com blocks crawlers; the links work for visitors |

Dutch articles changed (Admin API, each diffed against the text read just before):
douchekop-met-filter-belgie (3, 7), douchekop-ontkalken-azijn-of-citroenzuur (5, 6),
douchekop-met-filter-duitsland (2, 8), douchekop-met-filter-frankrijk (10),
douchen-boiler-warmtepomp-hoe-lang (1, 9), waterontharder-of-douchefilter (4), douche-woordenboek
(1, 7), douchekop-kiezen (1), douchekop-lekt-oplossen (1), regendouche-of-handdouche (1),
wat-kost-een-douchebeurt-emmertest (1).

Translations: the en/de/fr/es body translations of all 11 articles got the same changes (44 writes,
no userErrors), with the sentence changes in belgie and ontkalken translated to match, and the
source labels adjusted (e.g. KWR label now "Renovatie Totaal, Dutch" / "Niederländisch" /
"néerlandais" / "neerlandés"; glossary label "Callmepower – water hardness in Flanders (French
degrees)" and equivalents). Writes that only swap the Milieu Centraal address were compared
byte-for-byte with the read before: identical apart from the address.

Live check (55 pages: 11 articles in nl/en/de/fr/es, cache-buster, all 200, no challenge pages):
none of the flagged addresses appears any more (old Milieu Centraal, Nidda 2024, pidpa node, KWR,
Onderhoud_en_reiniging, Wohnglück, farys.be, dein-waf, topsectorenergie, Veolia Calcaire pdf), and
each new address appears once on every language version of its article.

Open points:
- Veolia: the France article still credits Veolia for 0.1–0.3 mg/l chlorine and the carafe tip,
  now without a link. A possible replacement is the veolia.fr FAQ on chlorine taste; it could not
  be opened from here (403), so it is not linked.
- bol.com: unchanged. In "Is Besjaar betrouwbaar?" the bol.com source label may not match the
  product it links to; Seobility did not flag it.

## 8. Pages with little text (Seobility, 2026-12-15)

Seobility flagged 5 URLs under its 500-word minimum. Its counts leave out the header menu and form
option lists, so they run about 200–380 words below a full-page count.

| URL (Seobility count) | Fix | Dutch page words, before → after (full-page count) |
|---|---|---|
| /pages/contact-us (360) | Theme: "Veelgestelde vragen aan de klantenservice" block under the form, 6 answers (where is my order, shipping costs, returns, faulty product, does it fit, ordering for a business), each with a link where one exists | 573 → 848 |
| /pages/zakelijk (487) | Theme: "Wat kun je zakelijk bestellen?" block after the 4 benefits (intro and 4 product-group cards) | 867 → 1009 |
| /collections/accessoires (368) | Collection description: 2 new paragraphs (which hose to choose; does the replacement filter fit) between the existing first paragraph and the guide link | 690 → 831 |
| /blogs/news?page=2 (456) | none: empty page 2, already unlinked and noindex,follow (section 4) | — |
| /policies/contact-information (316) | none: legal page, kept as is | — |

Theme (live theme 205785497927, commit bd93e71, published):
- `sections/main-contact.liquid`: new `<section class="bjq-help">` after the contact layout. Text in
  `locales/*.json` under `besjaar_ui.contact.help_*` (21 keys, nl/en/de/fr/es; tone as the other
  contact strings: je / you / du / vous / tú). Links go through `localized-internal-url`: track order,
  shipping policy, refund policy, `blogs['gids']`, `pages['zakelijk']`.
- `assets/besjaar-contact-wow.css`: styles appended. The help block has an extra 104px top margin
  because the support panel is shifted down by `top:104px` (besjaar-ui-pages.css) without taking space.
- `sections/besjaar-b2b.liquid`: `t_range_*` and `t_r1t`–`t_r4c` assigns in all 5 language branches,
  the block markup and 2 CSS lines.
- Facts come from the store: shipping and refund policies, terms (12 months warranty), product titles.

Collection and translations (Admin API, each write diffed against the read before):
- Accessoires description now has 4 paragraphs; first and last paragraphs unchanged. The en/de/fr/es
  translations were one outdated sentence each and are now full translations with localized guide links.
- Refund policy: en/de/fr/es translations now link the localized contact page instead of
  /pages/contact-us (a redirect). Only the href changed. The Dutch policy could not be changed:
  the API connection lacks the `write_legal_policies` permission, so its contact-form link still goes
  to /pages/contact-us and has to be changed in Shopify admin.

Live check (15 pages: 3 pages in nl/en/de/fr/es, cache-buster, all 200, no challenge pages): the help
block is on all 5 contact pages and the range block on all 5 zakelijk pages. All 25 help-block links
return 200 without a redirect. The refund policy translations link /en/pages/contact-us,
/de/pages/kontakt, /fr/pages/nous-contacter and /es/pages/contacto.

Open points:
- Accessoires: the Seobility estimate is about 509 words, just over the threshold.
- Address mismatch: contact page and contact-information policy say Dr. A.F. Philipsweg 37 B, 9403 AD
  Assen; the legal notice ("Fysiek adres") and the return address say Elbestraat 113, 9406 SV Assen.
  The en/de/fr/es refund policy translations name "Besjaar" as the return addressee, the Dutch
  "Univex B.V.".
- 2 draft glijstang products are in the accessoires collection; the new text does not mention them.

## 9. Canonical points to 4XX (Ahrefs, crawl 2026-12-15)

Ahrefs flagged 26 URLs: the English silver filter shower head with hose
(`/en/products/besjaar-shower-head-with-hose-and-filter-10-modes-silver`) with Shopify's search-tracking
parameters (`?_pos=…&_sid=…&_ss=r`), found on `/en/search?q=…` pages. All canonicalise to the clean
product URL, which Ahrefs saw as 429 (too many requests: Shopify throttled the crawler). Checked live:
the product URL returns 200, is indexable and has a self-canonical, so no canonical was broken.

How crawlers got there: every page's header links 5 popular search terms; search pages are
noindex,follow, and each links about 37 product URLs with tracking parameters. The language switcher
keeps the query, so the same searches also appear under other language folders.

Fix (live theme, commit c91c8b4, published): new `templates/robots.txt.liquid`, using Shopify's
documented pattern. It outputs `robots.default_groups` unchanged and adds, for `User-agent: *`:
`Disallow: /search`, `/en/search`, `/de/search`, `/fr/search`, `/es/search`. Explicit language
folders rather than `/*/search`, which would also match any path containing "/search". Add a line
if a language is added.

Live check: 87 → 92 rules. The `*` group is identical apart from the 5 new lines at its end, the
adsbot-google group is identical, and the Sitemap line is kept. Search pages still work for visitors
(200). Not chosen: removing the tracking parameters from search results, because Shopify's search
reports use them.

Side effect: a custom robots template does not output Shopify's comment block (header notes pointing
AI shopping agents to agents.md and the UCP endpoints, plus section comments). Crawlers ignore
comments; `/agents.md`, `/.well-known/ucp` and `/sitemap.xml` still return 200. To return to
Shopify's default exactly, delete `templates/robots.txt.liquid`.

Ahrefs: lower the crawl speed (e.g. 1–2 requests per second) to avoid further 429s, then re-crawl.
