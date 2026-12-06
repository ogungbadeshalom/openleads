# OpenLeads live benchmark — v5.6.1 · 2026-12-06

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 95% of requested leads returned
- **Evidence-backed emails:** 72% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 1% of people failed the person-name check
- **Median time per query:** 37.9s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 6 | 8 | 0 | 2 | 0 | 37.9 |  |
| marketing agencies in Miami | 10 | 8 | 3 | 0 | 7 | 0 | 35.9 |  |
| law firms in London | 10 | 7 | 8 | 0 | 2 | 0 | 60.0 |  |
| accountants in Toronto | 10 | 4 | 7 | 2 | 1 | 0 | 60.0 |  |
| software companies in Berlin | 10 | 0 | 10 | 0 | 0 | 0 | 60.0 |  |
| gyms in Sydney | 10 | 6 | 9 | 0 | 1 | 0 | 43.1 |  |
| fintech founders | 10 | 9 | 1 | 0 | 9 | 1 | 16.2 |  |
| AI startup founders | 10 | 6 | 5 | 0 | 5 | 0 | 33.8 |  |
| rust developers in Berlin | 10 | 10 | 8 | 0 | 2 | 0 | 50.4 |  |
| machine learning researchers | 10 | 10 | 4 | 3 | 3 | 0 | 35.9 |  |
| emails at stripe.com | 4 | 3 | 2 | 2 | 0 | 0 | 4.1 | sources ran out of results |
| real estate agents in Chicago | 10 | 4 | 10 | 0 | 0 | 0 | 28.0 |  |
| plumbers in Denver | 10 | 3 | 7 | 0 | 3 | 0 | 50.6 |  |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
