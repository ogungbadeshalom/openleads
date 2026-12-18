# OpenLeads live benchmark — v5.28.0 · 2026-12-18

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 87% of requested leads returned
- **Evidence-backed emails:** 63% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 0% of people failed the person-name check
- **Median time per query:** 45.3s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 4 | 6 | 0 | 4 | 0 | 35.0 |  |
| marketing agencies in Miami | 9 | 7 | 2 | 0 | 7 | 0 | 29.9 | local: degraded — overpass-api.de: HTTP 502 |
| law firms in London | 9 | 5 | 4 | 0 | 5 | 0 | 60.0 | edgar: failed — www.sec.gov: HTTP 403 (rate-limited or forbidden) |
| accountants in Toronto | 10 | 7 | 9 | 0 | 1 | 0 | 59.2 |  |
| software companies in Berlin | 10 | 2 | 8 | 0 | 2 | 0 | 57.7 |  |
| gyms in Sydney | 10 | 5 | 8 | 0 | 2 | 0 | 45.7 |  |
| fintech founders | 10 | 8 | 4 | 0 | 6 | 0 | 21.0 |  |
| AI startup founders | 10 | 6 | 6 | 0 | 4 | 0 | 9.2 |  |
| rust developers in Berlin | 10 | 10 | 7 | 0 | 3 | 0 | 52.5 |  |
| machine learning researchers | 10 | 10 | 4 | 3 | 3 | 0 | 45.3 |  |
| emails at stripe.com | 3 | 2 | 1 | 0 | 2 | 0 | 4.6 | sources ran out of results |
| real estate agents in Chicago | 4 | 0 | 4 | 0 | 0 | 0 | 33.2 | local: degraded — overpass.private.coffee: rejected: server error: its database is unavailable |
| plumbers in Denver | 8 | 3 | 5 | 0 | 3 | 0 | 60.0 | local: degraded — overpass.private.coffee: rejected: server error: its database is unavailable |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
