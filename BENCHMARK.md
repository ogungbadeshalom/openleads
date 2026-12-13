# OpenLeads live benchmark — v5.28.0 · 2026-12-13

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 83% of requested leads returned
- **Evidence-backed emails:** 61% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 1% of people failed the person-name check
- **Median time per query:** 40.0s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 3 | 1 | 2 | 0 | 1 | 0 | 30.8 | local: degraded — overpass.private.coffee: rejected: server error: its database is unavailable |
| marketing agencies in Miami | 10 | 8 | 3 | 0 | 7 | 0 | 41.1 |  |
| law firms in London | 10 | 7 | 6 | 0 | 4 | 0 | 58.2 |  |
| accountants in Toronto | 10 | 7 | 7 | 0 | 3 | 0 | 57.6 |  |
| software companies in Berlin | 10 | 3 | 7 | 0 | 3 | 0 | 39.2 |  |
| gyms in Sydney | 8 | 2 | 6 | 0 | 2 | 0 | 43.6 | local: degraded — overpass-api.de: HTTP 502 |
| fintech founders | 10 | 8 | 2 | 0 | 8 | 1 | 18.4 |  |
| AI startup founders | 10 | 7 | 5 | 0 | 5 | 0 | 13.1 |  |
| rust developers in Berlin | 10 | 10 | 7 | 0 | 3 | 0 | 51.6 |  |
| machine learning researchers | 10 | 10 | 4 | 3 | 3 | 0 | 40.0 |  |
| emails at stripe.com | 4 | 3 | 2 | 2 | 0 | 0 | 5.1 | sources ran out of results |
| real estate agents in Chicago | 5 | 1 | 5 | 0 | 0 | 0 | 35.0 | local: degraded — overpass.private.coffee: rejected: server error: its database is unavailable |
| plumbers in Denver | 8 | 3 | 5 | 0 | 3 | 0 | 60.0 | local: degraded — overpass.private.coffee: rejected: server error: its database is unavailable |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
