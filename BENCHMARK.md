# OpenLeads live benchmark — v5.28.0 · 2026-12-17

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 92% of requested leads returned
- **Evidence-backed emails:** 71% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 4% of people failed the person-name check
- **Median time per query:** 32.9s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 5 | 7 | 0 | 3 | 0 | 44.7 |  |
| marketing agencies in Miami | 10 | 8 | 3 | 0 | 7 | 0 | 45.7 |  |
| law firms in London | 9 | 5 | 5 | 1 | 3 | 0 | 30.9 | edgar: failed — www.sec.gov: HTTP 403 (rate-limited or forbidden) |
| accountants in Toronto | 10 | 4 | 10 | 0 | 0 | 0 | 20.7 |  |
| software companies in Berlin | 10 | 2 | 9 | 1 | 0 | 0 | 20.7 |  |
| gyms in Sydney | 10 | 3 | 10 | 0 | 0 | 0 | 32.9 |  |
| fintech founders | 10 | 8 | 3 | 0 | 7 | 1 | 16.3 |  |
| AI startup founders | 10 | 6 | 6 | 0 | 4 | 2 | 11.3 |  |
| rust developers in Berlin | 10 | 10 | 7 | 0 | 3 | 0 | 53.1 |  |
| machine learning researchers | 10 | 10 | 4 | 3 | 3 | 0 | 37.8 |  |
| emails at stripe.com | 3 | 2 | 1 | 0 | 2 | 0 | 4.6 | sources ran out of results |
| real estate agents in Chicago | 9 | 3 | 9 | 0 | 0 | 0 | 43.5 | local: degraded — overpass-api.de: HTTP 502 |
| plumbers in Denver | 8 | 3 | 5 | 0 | 3 | 0 | 60.0 | local: degraded — overpass→nominatim (all mirrors paused after recent failures) |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
