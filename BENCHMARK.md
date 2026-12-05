# OpenLeads live benchmark — v5.6.1 · 2026-12-05

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 95% of requested leads returned
- **Evidence-backed emails:** 68% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 1% of people failed the person-name check
- **Median time per query:** 43.0s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 5 | 8 | 0 | 2 | 0 | 45.4 |  |
| marketing agencies in Miami | 10 | 8 | 3 | 0 | 7 | 0 | 28.7 |  |
| law firms in London | 10 | 7 | 7 | 1 | 2 | 0 | 44.8 |  |
| accountants in Toronto | 10 | 7 | 4 | 2 | 4 | 0 | 60.0 |  |
| software companies in Berlin | 10 | 3 | 8 | 1 | 1 | 0 | 53.2 |  |
| gyms in Sydney | 10 | 3 | 10 | 0 | 0 | 0 | 45.0 |  |
| fintech founders | 10 | 9 | 1 | 0 | 9 | 1 | 15.9 |  |
| AI startup founders | 10 | 6 | 4 | 0 | 6 | 0 | 31.0 |  |
| rust developers in Berlin | 10 | 10 | 8 | 0 | 2 | 0 | 51.8 |  |
| machine learning researchers | 10 | 10 | 4 | 3 | 3 | 0 | 39.9 |  |
| emails at stripe.com | 4 | 3 | 2 | 2 | 0 | 0 | 4.5 | sources ran out of results |
| real estate agents in Chicago | 10 | 4 | 10 | 0 | 0 | 0 | 40.1 |  |
| plumbers in Denver | 10 | 3 | 7 | 0 | 3 | 0 | 43.0 |  |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
