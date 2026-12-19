# OpenLeads live benchmark — v5.28.0 · 2026-12-19

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 82% of requested leads returned
- **Evidence-backed emails:** 53% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 0% of people failed the person-name check
- **Median time per query:** 43.9s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 7 | 3 | 4 | 0 | 3 | 0 | 61.1 | local: degraded — overpass.private.coffee: rejected: server error: its database is unavailable |
| marketing agencies in Miami | 10 | 7 | 6 | 0 | 4 | 0 | 11.7 |  |
| law firms in London | 10 | 7 | 3 | 0 | 7 | 0 | 58.7 |  |
| accountants in Toronto | 5 | 3 | 2 | 0 | 3 | 0 | 23.9 | local: degraded — overpass→nominatim (all mirrors paused after recent failures) |
| software companies in Berlin | 10 | 1 | 9 | 0 | 1 | 0 | 60.0 |  |
| gyms in Sydney | 10 | 0 | 10 | 0 | 0 | 0 | 45.7 |  |
| fintech founders | 10 | 8 | 3 | 0 | 7 | 0 | 22.6 |  |
| AI startup founders | 10 | 6 | 4 | 0 | 6 | 0 | 10.7 |  |
| rust developers in Berlin | 10 | 10 | 7 | 0 | 3 | 0 | 43.9 |  |
| machine learning researchers | 10 | 10 | 0 | 0 | 10 | 0 | 45.0 |  |
| emails at stripe.com | 3 | 2 | 1 | 0 | 2 | 0 | 3.8 | sources ran out of results |
| real estate agents in Chicago | 5 | 1 | 4 | 0 | 1 | 0 | 27.5 | local: degraded — overpass.private.coffee: rejected: server error: its database is unavailable |
| plumbers in Denver | 7 | 3 | 4 | 0 | 3 | 0 | 60.0 | local: degraded — overpass-api.de: HTTP 502 |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
