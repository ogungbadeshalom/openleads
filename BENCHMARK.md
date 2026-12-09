# OpenLeads live benchmark — v5.6.1 · 2026-12-09

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 94% of requested leads returned
- **Evidence-backed emails:** 66% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 4% of people failed the person-name check
- **Median time per query:** 31.8s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 4 | 6 | 0 | 4 | 0 | 29.9 |  |
| marketing agencies in Miami | 10 | 8 | 3 | 0 | 7 | 0 | 48.5 |  |
| law firms in London | 10 | 6 | 6 | 0 | 4 | 0 | 23.3 |  |
| accountants in Toronto | 10 | 5 | 9 | 0 | 1 | 0 | 55.0 |  |
| software companies in Berlin | 10 | 0 | 10 | 0 | 0 | 0 | 20.1 |  |
| gyms in Sydney | 10 | 2 | 8 | 0 | 2 | 0 | 50.1 |  |
| fintech founders | 10 | 10 | 1 | 0 | 9 | 1 | 16.6 |  |
| AI startup founders | 10 | 9 | 4 | 0 | 6 | 2 | 9.3 |  |
| rust developers in Berlin | 10 | 10 | 8 | 0 | 2 | 0 | 53.0 |  |
| machine learning researchers | 10 | 10 | 4 | 3 | 3 | 0 | 38.0 |  |
| emails at stripe.com | 4 | 3 | 2 | 2 | 0 | 0 | 4.8 | sources ran out of results |
| real estate agents in Chicago | 8 | 4 | 7 | 0 | 1 | 0 | 31.8 | local: degraded — overpass.private.coffee: JSONDecodeError: Expecting value: line 1 column 1 (char 0) |
| plumbers in Denver | 10 | 3 | 7 | 0 | 3 | 0 | 46.0 |  |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
