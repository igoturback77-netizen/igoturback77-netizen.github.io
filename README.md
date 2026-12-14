# Seoul travel tools (2026)

Two static pages, no build step, no third-party requests.

- `index.html` — **Seoul Transit Card Comparison and Calculator** (page 1 below).
- `incheon-airport-late-night-transport/index.html` — **Incheon Airport Late-Night Transport
  Calculator** (page 2, at the bottom of this file): which train, limousine, night bus or taxi is
  still running when a flight lands late, and what it costs.

---

# Page 1 — Seoul Transit Card Comparison and Calculator (2026)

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
- `sitemap.xml` — two URLs, the root and the airport page.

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

---

# Page 2 — Incheon Airport Late-Night Transport Calculator (2026)

`incheon-airport-late-night-transport/index.html`, live at
https://igoturback77-netizen.github.io/incheon-airport-late-night-transport/

One question: **my flight lands at this hour, at this terminal — what is still running into Seoul,
and what does it cost?** Inputs are terminal, scheduled landing time, immigration lane (Korean
e-gate / foreign automatic gate / staffed desk), checked bag or cabin only, and one of four Seoul
zones (Seoul Station · Myeongdong, Hongdae · Sinchon, Gangnam · COEX, Jamsil · Lotte World).

Each option is either offered with the next departure, arrival time and fare, or marked as gone
with the time of its last departure. Ranking is by arrival time (fastest) and fare (cheapest).

## Data used (verified 14 December 2026)

| Item | Figure | Source |
| --- | --- | --- |
| AREX express, T1 / T2 | 22:48 / 22:40 last, 43 / 51 min to Seoul Station, ₩13,000 adult (₩9,500 child) | AREX timetable and fares |
| AREX all-stop, T1 / T2 | 23:38 / 23:32 last to Seoul Station, 60 / 67 min, ₩4,750 / ₩5,350 — Hongdae ₩4,650 / ₩5,250, 52 / 58 min | AREX fares |
| Later train 23:56 / 23:50 | terminates at Digital Media City — not offered as a Seoul option | AREX timetable |
| Limousine last from T1 | 6001 23:09, 6006 23:10, 6009 23:12, 6705A 23:15, 6015 23:19, 6002 23:29 (T2 20 min earlier) | Incheon Airport bus data, operators |
| Night buses | N6000 00:10–04:20, N6002 00:00–04:40, N6701 23:50–04:40, N6703 23:40–04:50 from T1; ₩17,000 / ₩18,000 adult | Incheon Airport, Seoul late-night buses |
| N6001 | discontinued 1 August 2025, merged into N6002 | Incheon Airport notice, 31 July 2025 |
| Taxi night bands | 20% 22:00–23:00 and 02:00–04:00 (₩5,800 flag, ₩120/131 m); 40% 23:00–02:00 (₩6,700 flag, ₩140/131 m); day ₩4,800, ₩100/131 m; Yeongjong toll ₩3,200; no out-of-city surcharge from ICN | Seoul city fare schedule, Incheon Airport taxi page |
| Taxi estimates by zone | Hongdae 49,000 / 58,200 / 67,300; Seoul Station 53,900 / 64,100 / 74,200; Gangnam 57,100 / 67,900 / 78,600; Jamsil 63,300 / 75,400 / 87,300 (day / 20% / 40%, toll included) | computed from the meter above and TMAP road distances |
| International Taxi fixed fares | ₩75,000 / 85,000 / 90,000 / 95,000 for zones B / C / D / E, toll included | Seoul price information (구간요금제) |
| Immigration | 8 min Korean e-gate, 15 foreign automatic gate, 35 staffed desk, +22 bag, +15 (T2: +20) in 09:00–11:00 and 16:30–19:30 | Incheon Airport, Ministry of Justice, 2026 queue reports |
| Seoul Station last trains | Line 1 00:48 / 00:12, Line 4 00:47 / 00:42 weekday; 23:44 weekend | MOLIT TAGO timetable |

## Model

- Ready at arrivals = landing + 15 min (gate to queue) + immigration + 22 min if a bag was checked +
  peak-hour allowance. Walks to the AREX gates (10 min T1, 12 T2), bus stops (5 / 8) and taxi rank
  (8 / 10) are then added per option.
- Trains: the express uses its exact 28-departure list; the all-stop service is modelled with a
  4-minute average wait on a 7–8 minute headway, with exact last departures.
- Buses: exact published departures per terminal; T2 departs 20 minutes earlier and rides 20 minutes
  longer, so both terminals reach the city at the same minute.
- Taxi: official meter applied to TMAP road distance, band chosen by boarding time, plus the toll.
  Labelled as a free-flow floor; congestion adds 10–20%.
- Gangnam and Jamsil also get an "AREX all-stop + taxi from Seoul Station" option, about a third of
  the price of a taxi from the airport.
- Not modelled: flight delays, seat availability, child fares, the ₩100 single-ticket surcharge.

## Affiliate links

Five, all labelled with `rel="sponsored noopener noreferrer"` and a disclosure: Klook activity 1163
(AREX express), 121308 (Incheon Airport Limousine Bus ticket — daytime routes only; the N-night buses
are not sold there), 74292 (SKT eSIM with a free T-money card) and 86208 (WOWPASS), each with
`?aid=147870`; and KKday product 121499 (CHECK iN SEOUL card with a data eSIM) with `?cid=28807`.
Activity 121308 was opened in the browser on 14 December 2026 with `?aid=147870`; the page loads and
the URL becomes `...?aid=147870&...&utm_campaign=147870`, so the tracking is live. The links never
feed the model: every figure comes from the official sources listed on the page.
