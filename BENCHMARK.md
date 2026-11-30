# OpenLeads live benchmark — v5.6.1 · 2026-11-30

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 90% of requested leads returned
- **Evidence-backed emails:** 64% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 1% of people failed the person-name check
- **Median time per query:** 52.7s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 4 | 1 | 3 | 0 | 1 | 0 | 46.9 | local: degraded — overpass-api.de: timed out |
| marketing agencies in Miami | 10 | 8 | 3 | 0 | 7 | 0 | 54.4 |  |
| law firms in London | 10 | 9 | 4 | 1 | 5 | 0 | 57.3 |  |
| accountants in Toronto | 9 | 4 | 9 | 0 | 0 | 0 | 35.5 | local: degraded — overpass→nominatim (all mirrors paused after recent failures) |
| software companies in Berlin | 10 | 3 | 7 | 0 | 3 | 0 | 59.1 |  |
| gyms in Sydney | 10 | 7 | 6 | 0 | 4 | 0 | 40.8 |  |
| fintech founders | 10 | 10 | 1 | 0 | 9 | 1 | 31.0 |  |
| AI startup founders | 10 | 7 | 6 | 0 | 4 | 0 | 25.8 |  |
| rust developers in Berlin | 10 | 10 | 8 | 0 | 2 | 0 | 52.7 |  |
| machine learning researchers | 10 | 10 | 2 | 4 | 4 | 0 | 58.7 |  |
| emails at stripe.com | 4 | 3 | 2 | 2 | 0 | 0 | 4.2 | sources ran out of results |
| real estate agents in Chicago | 10 | 6 | 9 | 1 | 0 | 0 | 57.5 |  |
| plumbers in Denver | 10 | 3 | 7 | 0 | 3 | 0 | 57.5 |  |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
