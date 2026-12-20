# OpenLeads live benchmark — v5.28.0 · 2026-12-20

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 93% of requested leads returned
- **Evidence-backed emails:** 65% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 0% of people failed the person-name check
- **Median time per query:** 31.6s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 6 | 7 | 0 | 3 | 0 | 35.0 |  |
| marketing agencies in Miami | 10 | 8 | 3 | 0 | 7 | 0 | 31.5 |  |
| law firms in London | 10 | 7 | 6 | 0 | 4 | 0 | 46.5 |  |
| accountants in Toronto | 10 | 4 | 7 | 0 | 3 | 0 | 29.1 |  |
| software companies in Berlin | 10 | 1 | 9 | 0 | 1 | 0 | 46.6 |  |
| gyms in Sydney | 10 | 1 | 9 | 0 | 1 | 0 | 31.3 |  |
| fintech founders | 10 | 8 | 4 | 0 | 6 | 0 | 19.6 |  |
| AI startup founders | 10 | 6 | 4 | 0 | 6 | 0 | 14.1 |  |
| rust developers in Berlin | 10 | 10 | 7 | 0 | 3 | 0 | 52.1 |  |
| machine learning researchers | 10 | 10 | 4 | 3 | 3 | 0 | 41.6 |  |
| emails at stripe.com | 3 | 2 | 1 | 0 | 2 | 0 | 5.0 | sources ran out of results |
| real estate agents in Chicago | 10 | 4 | 10 | 0 | 0 | 0 | 31.6 |  |
| plumbers in Denver | 8 | 3 | 5 | 0 | 3 | 0 | 60.0 | local: degraded — overpass→nominatim (all mirrors paused after recent failures) |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
