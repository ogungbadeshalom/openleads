# OpenLeads live benchmark — v5.6.1 · 2026-12-08

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 95% of requested leads returned
- **Evidence-backed emails:** 70% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 1% of people failed the person-name check
- **Median time per query:** 31.3s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 5 | 7 | 0 | 3 | 0 | 19.6 |  |
| marketing agencies in Miami | 10 | 8 | 3 | 0 | 7 | 0 | 35.6 |  |
| law firms in London | 10 | 7 | 7 | 2 | 1 | 0 | 43.7 |  |
| accountants in Toronto | 10 | 7 | 5 | 0 | 5 | 0 | 27.6 |  |
| software companies in Berlin | 10 | 0 | 10 | 0 | 0 | 0 | 31.3 |  |
| gyms in Sydney | 10 | 7 | 9 | 0 | 1 | 0 | 59.3 |  |
| fintech founders | 10 | 9 | 1 | 0 | 9 | 1 | 16.2 |  |
| AI startup founders | 10 | 6 | 7 | 0 | 3 | 0 | 5.7 |  |
| rust developers in Berlin | 10 | 10 | 8 | 0 | 2 | 0 | 51.4 |  |
| machine learning researchers | 10 | 10 | 4 | 3 | 3 | 0 | 39.7 |  |
| emails at stripe.com | 4 | 3 | 2 | 2 | 0 | 0 | 4.0 | sources ran out of results |
| real estate agents in Chicago | 10 | 6 | 9 | 1 | 0 | 0 | 32.2 |  |
| plumbers in Denver | 10 | 3 | 7 | 0 | 3 | 0 | 31.3 |  |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
