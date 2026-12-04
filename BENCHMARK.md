# OpenLeads live benchmark — v5.6.1 · 2026-12-04

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 91% of requested leads returned
- **Evidence-backed emails:** 69% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 2% of people failed the person-name check
- **Median time per query:** 40.9s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 8 | 4 | 5 | 0 | 3 | 0 | 41.0 | local: degraded — overpass-api.de: HTTP 502 |
| marketing agencies in Miami | 10 | 8 | 3 | 0 | 7 | 0 | 35.1 |  |
| law firms in London | 6 | 3 | 4 | 1 | 1 | 0 | 39.3 | edgar: failed — www.sec.gov: HTTP 403 (rate-limited or forbidden) |
| accountants in Toronto | 10 | 6 | 7 | 0 | 3 | 0 | 27.6 |  |
| software companies in Berlin | 10 | 1 | 9 | 0 | 1 | 0 | 60.0 |  |
| gyms in Sydney | 10 | 2 | 8 | 0 | 2 | 0 | 44.1 |  |
| fintech founders | 10 | 9 | 1 | 0 | 9 | 1 | 24.7 |  |
| AI startup founders | 10 | 5 | 5 | 0 | 5 | 0 | 47.0 |  |
| rust developers in Berlin | 10 | 10 | 8 | 0 | 2 | 0 | 50.4 |  |
| machine learning researchers | 10 | 10 | 4 | 3 | 3 | 0 | 40.9 |  |
| emails at stripe.com | 4 | 3 | 2 | 2 | 0 | 0 | 4.0 | sources ran out of results |
| real estate agents in Chicago | 10 | 4 | 10 | 0 | 0 | 0 | 39.0 |  |
| plumbers in Denver | 10 | 1 | 9 | 0 | 1 | 0 | 46.6 |  |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
