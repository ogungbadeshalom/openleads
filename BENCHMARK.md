# OpenLeads live benchmark — v5.28.0 · 2026-12-26

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 93% of requested leads returned
- **Evidence-backed emails:** 74% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 0% of people failed the person-name check
- **Median time per query:** 33.5s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 4 | 6 | 0 | 4 | 0 | 35.3 |  |
| marketing agencies in Miami | 10 | 7 | 6 | 0 | 4 | 0 | 11.3 |  |
| law firms in London | 10 | 3 | 10 | 0 | 0 | 0 | 40.0 |  |
| accountants in Toronto | 10 | 4 | 9 | 0 | 1 | 0 | 55.7 |  |
| software companies in Berlin | 10 | 3 | 7 | 0 | 3 | 0 | 33.5 |  |
| gyms in Sydney | 10 | 0 | 10 | 0 | 0 | 0 | 16.1 |  |
| fintech founders | 10 | 8 | 4 | 0 | 6 | 0 | 26.6 |  |
| AI startup founders | 10 | 7 | 7 | 0 | 3 | 0 | 10.0 |  |
| rust developers in Berlin | 10 | 10 | 7 | 0 | 3 | 0 | 50.8 |  |
| machine learning researchers | 10 | 10 | 4 | 4 | 2 | 0 | 48.6 |  |
| emails at stripe.com | 3 | 2 | 1 | 0 | 2 | 0 | 3.9 | sources ran out of results |
| real estate agents in Chicago | 10 | 4 | 10 | 0 | 0 | 0 | 27.8 |  |
| plumbers in Denver | 8 | 3 | 5 | 0 | 3 | 0 | 58.4 | sources ran out of results |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
