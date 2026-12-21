# OpenLeads live benchmark — v5.28.0 · 2026-12-21

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 93% of requested leads returned
- **Evidence-backed emails:** 69% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 0% of people failed the person-name check
- **Median time per query:** 39.0s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 2 | 8 | 0 | 2 | 0 | 51.0 |  |
| marketing agencies in Miami | 10 | 8 | 3 | 0 | 7 | 0 | 52.2 |  |
| law firms in London | 10 | 4 | 7 | 1 | 2 | 0 | 43.0 |  |
| accountants in Toronto | 10 | 5 | 8 | 0 | 2 | 0 | 39.0 |  |
| software companies in Berlin | 10 | 0 | 10 | 0 | 0 | 0 | 30.5 |  |
| gyms in Sydney | 10 | 2 | 8 | 0 | 2 | 0 | 35.6 |  |
| fintech founders | 10 | 8 | 4 | 0 | 6 | 0 | 24.1 |  |
| AI startup founders | 10 | 6 | 4 | 0 | 6 | 0 | 10.4 |  |
| rust developers in Berlin | 10 | 10 | 7 | 0 | 3 | 0 | 52.0 |  |
| machine learning researchers | 10 | 10 | 4 | 3 | 3 | 0 | 39.7 |  |
| emails at stripe.com | 3 | 2 | 1 | 0 | 2 | 0 | 4.9 | sources ran out of results |
| real estate agents in Chicago | 10 | 6 | 9 | 1 | 0 | 0 | 31.3 |  |
| plumbers in Denver | 8 | 3 | 5 | 0 | 3 | 0 | 60.0 | local: degraded — overpass→nominatim (all mirrors paused after recent failures) |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
