# OpenLeads live benchmark — v5.28.0 · 2027-01-01

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 93% of requested leads returned
- **Evidence-backed emails:** 65% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 0% of people failed the person-name check
- **Median time per query:** 35.7s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 4 | 6 | 0 | 4 | 0 | 24.4 |  |
| marketing agencies in Miami | 10 | 7 | 6 | 0 | 4 | 0 | 12.6 |  |
| law firms in London | 10 | 3 | 10 | 0 | 0 | 0 | 35.7 |  |
| accountants in Toronto | 10 | 4 | 9 | 0 | 1 | 0 | 56.9 |  |
| software companies in Berlin | 10 | 3 | 7 | 0 | 3 | 0 | 38.1 |  |
| gyms in Sydney | 10 | 0 | 10 | 0 | 0 | 0 | 37.8 |  |
| fintech founders | 10 | 8 | 3 | 0 | 7 | 0 | 24.9 |  |
| AI startup founders | 10 | 7 | 5 | 0 | 5 | 0 | 27.0 |  |
| rust developers in Berlin | 10 | 10 | 7 | 0 | 3 | 0 | 52.0 |  |
| machine learning researchers | 10 | 10 | 0 | 0 | 10 | 0 | 38.2 |  |
| emails at stripe.com | 3 | 2 | 1 | 0 | 2 | 0 | 4.3 | sources ran out of results |
| real estate agents in Chicago | 10 | 4 | 10 | 0 | 0 | 0 | 29.2 |  |
| plumbers in Denver | 8 | 3 | 5 | 0 | 3 | 0 | 58.3 | sources ran out of results |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
