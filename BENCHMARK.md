# OpenLeads live benchmark — v5.28.0 · 2026-12-22

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 83% of requested leads returned
- **Evidence-backed emails:** 70% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 0% of people failed the person-name check
- **Median time per query:** 45.0s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 7 | 6 | 0 | 4 | 0 | 61.1 |  |
| marketing agencies in Miami | 10 | 7 | 6 | 0 | 4 | 0 | 10.9 |  |
| law firms in London | 3 | 2 | 1 | 0 | 2 | 0 | 63.7 | edgar: failed — www.sec.gov: HTTP 403 (rate-limited or forbidden) |
| accountants in Toronto | 10 | 7 | 9 | 0 | 1 | 0 | 31.9 |  |
| software companies in Berlin | 10 | 1 | 9 | 0 | 1 | 0 | 60.0 |  |
| gyms in Sydney | 10 | 2 | 8 | 0 | 2 | 0 | 60.0 |  |
| fintech founders | 10 | 8 | 4 | 0 | 6 | 0 | 23.4 |  |
| AI startup founders | 10 | 6 | 6 | 0 | 4 | 0 | 34.1 |  |
| rust developers in Berlin | 10 | 10 | 7 | 0 | 3 | 0 | 51.9 |  |
| machine learning researchers | 10 | 10 | 4 | 3 | 3 | 0 | 45.0 |  |
| emails at stripe.com | 3 | 2 | 1 | 0 | 2 | 0 | 4.7 | sources ran out of results |
| real estate agents in Chicago | 8 | 3 | 8 | 0 | 0 | 0 | 41.3 | local: degraded — overpass.private.coffee: rejected: server error: its database is unavailable |
| plumbers in Denver | 4 | 0 | 4 | 0 | 0 | 0 | 60.0 | local: degraded — overpass-api.de: HTTP 502 |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
