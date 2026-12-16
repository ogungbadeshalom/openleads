# OpenLeads live benchmark — v5.28.0 · 2026-12-16

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 89% of requested leads returned
- **Evidence-backed emails:** 68% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 4% of people failed the person-name check
- **Median time per query:** 46.4s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 7 | 5 | 7 | 0 | 0 | 0 | 35.1 | local: degraded — overpass.private.coffee: rejected: server error: its database is unavailable |
| marketing agencies in Miami | 10 | 8 | 3 | 0 | 7 | 0 | 49.0 |  |
| law firms in London | 10 | 5 | 6 | 0 | 4 | 0 | 60.0 |  |
| accountants in Toronto | 8 | 5 | 5 | 0 | 3 | 0 | 33.2 | local: degraded — overpass→nominatim (all mirrors paused after recent failures) |
| software companies in Berlin | 10 | 0 | 10 | 0 | 0 | 0 | 60.0 |  |
| gyms in Sydney | 10 | 3 | 9 | 0 | 1 | 0 | 46.4 |  |
| fintech founders | 10 | 8 | 3 | 0 | 7 | 1 | 17.8 |  |
| AI startup founders | 10 | 6 | 6 | 0 | 4 | 2 | 8.7 |  |
| rust developers in Berlin | 10 | 10 | 7 | 0 | 3 | 0 | 53.1 |  |
| machine learning researchers | 10 | 10 | 4 | 3 | 3 | 0 | 51.5 |  |
| emails at stripe.com | 3 | 2 | 1 | 0 | 2 | 0 | 4.6 | sources ran out of results |
| real estate agents in Chicago | 10 | 4 | 10 | 0 | 0 | 0 | 38.5 |  |
| plumbers in Denver | 8 | 3 | 5 | 0 | 3 | 0 | 60.0 | local: degraded — overpass-api.de: HTTP 502 |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
