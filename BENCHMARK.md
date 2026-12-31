# OpenLeads live benchmark — v5.28.0 · 2026-12-31

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 93% of requested leads returned
- **Evidence-backed emails:** 74% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 0% of people failed the person-name check
- **Median time per query:** 27.7s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 4 | 6 | 0 | 4 | 0 | 22.6 |  |
| marketing agencies in Miami | 10 | 7 | 6 | 0 | 4 | 0 | 12.9 |  |
| law firms in London | 10 | 3 | 10 | 0 | 0 | 0 | 29.1 |  |
| accountants in Toronto | 10 | 4 | 9 | 0 | 1 | 0 | 54.7 |  |
| software companies in Berlin | 10 | 3 | 7 | 0 | 3 | 0 | 31.2 |  |
| gyms in Sydney | 10 | 0 | 10 | 0 | 0 | 0 | 24.3 |  |
| fintech founders | 10 | 8 | 4 | 0 | 6 | 0 | 23.2 |  |
| AI startup founders | 10 | 7 | 6 | 0 | 4 | 0 | 10.1 |  |
| rust developers in Berlin | 10 | 10 | 7 | 0 | 3 | 0 | 50.4 |  |
| machine learning researchers | 10 | 10 | 4 | 4 | 2 | 0 | 44.3 |  |
| emails at stripe.com | 3 | 2 | 1 | 0 | 2 | 0 | 3.4 | sources ran out of results |
| real estate agents in Chicago | 10 | 4 | 10 | 0 | 0 | 0 | 27.7 |  |
| plumbers in Denver | 8 | 3 | 5 | 0 | 3 | 0 | 58.4 | sources ran out of results |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
