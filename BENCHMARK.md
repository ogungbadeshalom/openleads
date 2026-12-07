# OpenLeads live benchmark — v5.6.1 · 2026-12-07

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 92% of requested leads returned
- **Evidence-backed emails:** 66% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 1% of people failed the person-name check
- **Median time per query:** 42.2s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 8 | 2 | 6 | 0 | 2 | 0 | 33.7 | local: degraded — overpass-api.de: HTTP 502 |
| marketing agencies in Miami | 10 | 8 | 3 | 0 | 7 | 0 | 59.6 |  |
| law firms in London | 8 | 6 | 3 | 0 | 5 | 0 | 60.0 | edgar: failed — www.sec.gov: HTTP 403 (rate-limited or forbidden) |
| accountants in Toronto | 10 | 4 | 9 | 0 | 1 | 0 | 60.0 |  |
| software companies in Berlin | 10 | 0 | 10 | 0 | 0 | 0 | 60.0 |  |
| gyms in Sydney | 10 | 6 | 7 | 0 | 3 | 0 | 42.2 |  |
| fintech founders | 10 | 8 | 3 | 0 | 7 | 1 | 17.1 |  |
| AI startup founders | 10 | 9 | 4 | 0 | 6 | 0 | 11.1 |  |
| rust developers in Berlin | 10 | 10 | 8 | 0 | 2 | 0 | 52.0 |  |
| machine learning researchers | 10 | 10 | 4 | 3 | 3 | 0 | 40.0 |  |
| emails at stripe.com | 4 | 3 | 2 | 2 | 0 | 0 | 4.7 | sources ran out of results |
| real estate agents in Chicago | 9 | 5 | 7 | 1 | 1 | 0 | 31.5 | local: degraded — overpass-api.de: HTTP 502 |
| plumbers in Denver | 10 | 3 | 7 | 0 | 3 | 0 | 45.6 |  |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
