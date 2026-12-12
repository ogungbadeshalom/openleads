# OpenLeads live benchmark — v5.28.0 · 2026-12-12

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 94% of requested leads returned
- **Evidence-backed emails:** 64% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 1% of people failed the person-name check
- **Median time per query:** 41.6s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 4 | 8 | 0 | 2 | 0 | 22.7 |  |
| marketing agencies in Miami | 10 | 6 | 4 | 0 | 6 | 0 | 23.6 |  |
| law firms in London | 10 | 6 | 4 | 0 | 6 | 0 | 60.0 |  |
| accountants in Toronto | 10 | 7 | 6 | 0 | 4 | 0 | 60.0 |  |
| software companies in Berlin | 10 | 3 | 7 | 0 | 3 | 0 | 41.6 |  |
| gyms in Sydney | 10 | 4 | 9 | 0 | 1 | 0 | 56.7 |  |
| fintech founders | 10 | 8 | 2 | 0 | 8 | 1 | 16.5 |  |
| AI startup founders | 10 | 8 | 4 | 0 | 6 | 0 | 11.9 |  |
| rust developers in Berlin | 10 | 10 | 8 | 0 | 2 | 0 | 50.6 |  |
| machine learning researchers | 10 | 10 | 4 | 3 | 3 | 0 | 43.2 |  |
| emails at stripe.com | 4 | 3 | 2 | 2 | 0 | 0 | 4.2 | sources ran out of results |
| real estate agents in Chicago | 10 | 4 | 10 | 0 | 0 | 0 | 20.8 |  |
| plumbers in Denver | 8 | 3 | 5 | 0 | 3 | 0 | 60.0 | local: degraded — overpass→nominatim (all mirrors paused after recent failures) |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
