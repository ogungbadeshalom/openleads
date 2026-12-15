# OpenLeads live benchmark — v5.28.0 · 2026-12-15

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 87% of requested leads returned
- **Evidence-backed emails:** 56% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 3% of people failed the person-name check
- **Median time per query:** 39.4s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 4 | 8 | 0 | 2 | 0 | 39.4 |  |
| marketing agencies in Miami | 10 | 8 | 3 | 0 | 7 | 0 | 32.9 |  |
| law firms in London | 10 | 5 | 5 | 0 | 5 | 0 | 45.1 |  |
| accountants in Toronto | 10 | 5 | 5 | 0 | 5 | 0 | 60.0 |  |
| software companies in Berlin | 10 | 3 | 7 | 0 | 3 | 0 | 38.5 |  |
| gyms in Sydney | 10 | 4 | 6 | 0 | 4 | 0 | 48.3 |  |
| fintech founders | 10 | 8 | 2 | 0 | 8 | 1 | 16.1 |  |
| AI startup founders | 10 | 7 | 5 | 0 | 5 | 1 | 9.0 |  |
| rust developers in Berlin | 10 | 10 | 7 | 0 | 3 | 0 | 50.9 |  |
| machine learning researchers | 10 | 10 | 4 | 3 | 3 | 0 | 43.3 |  |
| emails at stripe.com | 3 | 2 | 1 | 0 | 2 | 0 | 3.8 | sources ran out of results |
| real estate agents in Chicago | 2 | 0 | 2 | 0 | 0 | 0 | 33.7 | local: degraded — overpass-api.de: HTTP 502 |
| plumbers in Denver | 8 | 3 | 5 | 0 | 3 | 0 | 60.0 | local: degraded — overpass→nominatim (all mirrors paused after recent failures) |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
