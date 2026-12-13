# Seoul Transit Pass Calculator (2026)

A single static page that answers one question in exact won: **is the Seoul Climate Card
short-term pass cheaper than T-money for my trip?**

- `index.html` — the calculator, 2026 pass price table, break-even grid, coverage rules, FAQ,
  Schema.org `WebApplication` + `FAQPage` JSON-LD. Self-contained: no fonts, scripts, trackers
  or requests to third parties.
- `llms.txt` — plain-text summary for AI answer engines.
- `robots.txt` — allows search engines and the main AI crawlers, points to the sitemap.
- `sitemap.xml` — single URL.

## Fares used (verified 13 December 2026)

| Item | Value | Source |
| --- | --- | --- |
| Climate Card 1 / 2 / 3 / 5 / 7 days | ₩5,000 / 8,000 / 10,000 / 15,000 / 20,000 | Seoul Metropolitan Government |
| Physical Climate Card | ₩3,000 (one-off) | Seoul Metropolitan Government |
| Youth 7-day pass (13–18) | ₩13,000, until 31 Dec 2026 | Seoul Metropolitan Government FAQ |
| T-money subway | ₩1,550 (card) | Seoul price information |
| T-money city bus | ₩1,500 | Seoul price information |
| Shinbundang Line surcharge | ₩700–₩2,200 per trip | Shinbundang Line |
| AREX all-stop, Seoul Stn → T1 | ₩4,750 | Airport Railroad |

## Calculator model

- T-money total = rides × fare + extras (one fare per journey, up to four 30-minute transfers).
- Climate Card total = cheapest mix of passes for the number of days (dynamic programming over
  1/2/3/5/7-day denominations, with light days falling back to per-ride) + ₩3,000 card +
  uncovered extras. The airport leg is the only extra the pass absorbs, and only outbound.
- Distance surcharges, the ₩100 single-journey surcharge and the pre-06:30 discount are excluded.

Deployed with GitHub Pages from the `main` branch root.
