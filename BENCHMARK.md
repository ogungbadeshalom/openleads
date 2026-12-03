# OpenLeads live benchmark — v5.6.1 · 2026-12-03

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 95% of requested leads returned
- **Evidence-backed emails:** 72% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 3% of people failed the person-name check
- **Median time per query:** 44.1s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 3 | 8 | 0 | 2 | 0 | 59.0 |  |
| marketing agencies in Miami | 10 | 8 | 3 | 0 | 7 | 0 | 53.6 |  |
| law firms in London | 10 | 5 | 9 | 0 | 1 | 0 | 60.0 |  |
| accountants in Toronto | 10 | 6 | 8 | 0 | 2 | 0 | 57.5 |  |
| software companies in Berlin | 10 | 0 | 10 | 0 | 0 | 0 | 60.0 |  |
| gyms in Sydney | 10 | 0 | 10 | 0 | 0 | 0 | 42.8 |  |
| fintech founders | 10 | 10 | 1 | 0 | 9 | 1 | 23.2 |  |
| AI startup founders | 10 | 9 | 5 | 0 | 5 | 1 | 10.4 |  |
| rust developers in Berlin | 10 | 10 | 9 | 0 | 1 | 0 | 43.8 |  |
| machine learning researchers | 10 | 10 | 3 | 3 | 4 | 0 | 34.6 |  |
| emails at stripe.com | 4 | 3 | 2 | 2 | 0 | 0 | 4.4 | sources ran out of results |
| real estate agents in Chicago | 9 | 5 | 7 | 1 | 1 | 0 | 44.1 | local: degraded — overpass-api.de: timed out |
| plumbers in Denver | 10 | 3 | 7 | 0 | 3 | 0 | 50.9 |  |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
