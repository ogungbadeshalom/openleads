# OpenLeads live benchmark — v5.6.1 · 2026-12-10

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 84% of requested leads returned
- **Evidence-backed emails:** 57% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 5% of people failed the person-name check
- **Median time per query:** 45.0s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 2 | 8 | 0 | 2 | 0 | 47.6 |  |
| marketing agencies in Miami | 10 | 8 | 3 | 0 | 7 | 0 | 41.9 |  |
| law firms in London | 2 | 1 | 1 | 0 | 1 | 0 | 64.9 | edgar: failed — www.sec.gov: HTTP 403 (rate-limited or forbidden) |
| accountants in Toronto | 6 | 0 | 6 | 0 | 0 | 0 | 58.1 | local: degraded — overpass→nominatim (all mirrors paused after recent failures) |
| software companies in Berlin | 10 | 3 | 7 | 0 | 3 | 0 | 42.8 |  |
| gyms in Sydney | 10 | 4 | 6 | 0 | 4 | 0 | 45.0 |  |
| fintech founders | 10 | 8 | 2 | 0 | 8 | 1 | 30.6 |  |
| AI startup founders | 10 | 5 | 7 | 0 | 3 | 2 | 14.3 |  |
| rust developers in Berlin | 10 | 10 | 8 | 0 | 2 | 0 | 52.5 |  |
| machine learning researchers | 10 | 10 | 0 | 0 | 10 | 0 | 45.7 |  |
| emails at stripe.com | 4 | 3 | 2 | 2 | 0 | 0 | 5.7 | sources ran out of results |
| real estate agents in Chicago | 7 | 4 | 3 | 0 | 4 | 0 | 53.7 | local: degraded — overpass-api.de: HTTP 502 |
| plumbers in Denver | 10 | 3 | 7 | 0 | 3 | 0 | 31.7 |  |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
