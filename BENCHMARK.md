# OpenLeads live benchmark — v5.28.0 · 2026-12-25

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 90% of requested leads returned
- **Evidence-backed emails:** 74% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 0% of people failed the person-name check
- **Median time per query:** 40.8s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 4 | 6 | 0 | 4 | 0 | 29.4 |  |
| marketing agencies in Miami | 10 | 7 | 6 | 0 | 4 | 0 | 12.1 |  |
| law firms in London | 10 | 3 | 10 | 0 | 0 | 0 | 40.0 |  |
| accountants in Toronto | 6 | 1 | 5 | 0 | 1 | 0 | 60.0 | local: degraded — overpass-api.de: timed out |
| software companies in Berlin | 10 | 1 | 9 | 0 | 1 | 0 | 60.0 |  |
| gyms in Sydney | 10 | 5 | 8 | 0 | 2 | 0 | 48.4 |  |
| fintech founders | 10 | 8 | 4 | 0 | 6 | 0 | 27.2 |  |
| AI startup founders | 10 | 7 | 7 | 0 | 3 | 0 | 40.8 |  |
| rust developers in Berlin | 10 | 10 | 7 | 0 | 3 | 0 | 52.6 |  |
| machine learning researchers | 10 | 10 | 4 | 4 | 2 | 0 | 44.9 |  |
| emails at stripe.com | 3 | 2 | 1 | 0 | 2 | 0 | 4.0 | sources ran out of results |
| real estate agents in Chicago | 10 | 4 | 10 | 0 | 0 | 0 | 28.6 |  |
| plumbers in Denver | 8 | 3 | 5 | 0 | 3 | 0 | 59.3 | local: degraded — overpass-api.de: timed out |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
