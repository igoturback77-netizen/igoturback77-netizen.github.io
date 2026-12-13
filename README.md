# Seoul Transit Card Comparison and Calculator (2026)

A single static page that answers one question in exact won: **which of the six cards that
work on Seoul transport should I buy for my trip — and what will it cost?**

- `index.html` — the calculator (trip length, rides per day, fare, Climate Card type, need for a
  payment/exchange card, paid attractions, airport and Shinbundang extras), the six-card
  comparison table, Climate Card price and break-even grids, the foreign-card rules, coverage,
  where to buy each card, 14 FAQs, Schema.org `WebApplication` + `FAQPage` JSON-LD. Self-contained:
  no fonts, scripts, trackers or requests to third parties — the only outbound calls are the plain
  links a visitor clicks (a few of them affiliate links, below).
- `llms.txt` — plain-text summary for AI answer engines.
- `robots.txt` — allows search engines and the main AI crawlers, points to the sitemap.
- `sitemap.xml` — single URL.

## Affiliate links

Four Klook activity links carry the affiliate ID `147870` (`?aid=147870`, on `www.klook.com`
activity URLs only — the `s.klook.com` short links are never used), and one KKday product page
carries the campaign ID `28807` (`?cid=28807`, on the `www.kkday.com/en/product/` page). They sit
in the "Travel add-ons" section and, contextually, in the calculator result when WOWPASS or
Discover Seoul Pass is recommended, when the visitor says they need a prepaid card (which shows
the CHECK iN SEOUL and WOWPASS pre-order links side by side), or when the airport extra is ticked.
Every one is marked `rel="sponsored noopener noreferrer"` and labelled as an affiliate link with
a disclosure.

| Product | Link |
| --- | --- |
| AREX Incheon Airport Express Train | `.../activity/1163-airport-to-seoul-city-center-arex-train-incheon/?aid=147870` |
| Discover Seoul Pass | `.../activity/3819-discover-seoul-pass-seoul/?aid=147870` |
| Korea eSIM, SKT unlimited data | `.../activity/74292-4g-esim-southkorea/?aid=147870` |
| WOWPASS Card (pre-order) | `.../activity/86208-wowpass-card-seoul/?aid=147870` |
| CHECK iN SEOUL card with a data eSIM | `https://www.kkday.com/en/product/121499-korea-esim-unlimited-data-south-korea?cid=28807` |

The links never enter the calculation: all prices and fares come from the official sources below,
and the Climate Card short-term pass — the usual cheapest answer — has no affiliate link. The AREX
link sells the non-stop express; the ₩4,750 airport extra in the model is the all-stop train. The
eSIM link is a standalone data plan (2–90 days, up to 100 Mbps, a free T-money card on plans of 3
days or more); it is separate from the free 5-day eSIM that every Discover Seoul Pass has included
since 1 July 2026. The KKday link is the "eSIM + CHECK iN SEOUL" package of product 121499 (4.4
from 2,295 reviews, 40,000+ sold, no cancellation): the data eSIM is installed from a QR code and
the CHECK iN SEOUL card is collected with the voucher barcode at the self-service kiosk in Incheon
Airport T1 or T2, passport in hand. KKday also sells the card inside its LG U+ physical-SIM
product 20721 (4.8 from 2,631 reviews), collected at the LG U+ airport counter — not linked here
because the site already links a data eSIM and a physical SIM would replace the visitor's own.

## Cards covered and the figures used (verified 13 December 2026)

| Card | Card fee | Transit | Source |
| --- | --- | --- | --- |
| Climate Card 1 / 2 / 3 / 5 / 7 days | ₩5,000 / 8,000 / 10,000 / 15,000 / 20,000 | Seoul subway + Seoul-licensed buses, unlimited | Seoul Metropolitan Government |
| Climate Card physical card | ₩3,000 (one-off); mobile ₩0 | — | Seoul Metropolitan Government |
| Youth 7-day pass (13–18) | ₩13,000, published until 1 Jan 2027 | — | SMG short-term FAQ |
| T-money | ₩3,000; Travel Card ₩4,000; Travel Card+ ₩6,000 | Nationwide subway/bus/taxi | Tmoney |
| WOWPASS | ₩6,000 (₩5,500 pre-booked) + ₩500 first transit load | Nationwide via T-money | WOWPASS FAQ |
| CHECK iN SEOUL | ₩5,000 | Nationwide via eZL | CHECK iN SEOUL FAQ |
| NAMANE | ₩7,000 custom (character ₩6,000–10,000) | Nationwide via Rail+ | NAMANE |
| Discover Seoul Pass | ₩49,000 Pick 3 / ₩70,000 Pick 3 Theme Park / ₩90,000 72h / ₩130,000 120h | Card Pass only, normal fares | Discover Seoul Pass FAQ |
| Seoul subway / city bus fare | ₩1,550 / ₩1,500 (single ticket ₩1,650 + ₩500 deposit) | — | Seoul price information |
| Foreign cards at machines | 440 machines, 273 stations, Lines 1–8, ~3.7% fee; no gate tap | — | SMG, 17 March 2026 |

## Calculator model

- Per-ride cards: rides × fare + card fee + extras. WOWPASS also carries its ₩500 transit-load fee.
- Climate Card: the cheapest combination of 1/2/3/5/7-day passes covering every day of the trip
  (dynamic programming), + ₩3,000 physical card (or ₩0 mobile), + extras. The airport leg is the
  only extra the pass absorbs, and only outbound (₩4,750 of the ₩9,500 round trip).
- Discover Seoul Pass: Pick 3 Basic ₩49,000 up to 5 days, 120-hour All-Inclusive ₩130,000 beyond,
  + normal fares, netted against ₩25,000 per paid attraction the visitor says they would visit.
- Recommendation engine: transport-only → cheapest of Climate Card / T-money. Prepaid → cheapest
  single prepaid card versus best transit card + cheapest prepaid fee. Custom design → NAMANE alone
  versus transit card + NAMANE. Sightseeing → Discover Seoul Pass net versus transit card + tickets.
- Excluded: the ~3.7% foreign-card fee, FX margins, the ₩500 T-money refund fee, distance
  surcharges, the ₩100 single-journey surcharge and the pre-06:30 discount.

Deployed with GitHub Pages from the `main` branch root.
