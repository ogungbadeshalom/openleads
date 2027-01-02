# OpenLeads live benchmark — v5.28.0 · 2027-01-02

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 91% of requested leads returned
- **Evidence-backed emails:** 58% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 0% of people failed the person-name check
- **Median time per query:** 11.1s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 4 | 6 | 0 | 4 | 0 | 31.1 |  |
| marketing agencies in Miami | 10 | 7 | 6 | 0 | 4 | 0 | 11.1 |  |
| law firms in London | 10 | 1 | 9 | 0 | 1 | 0 | 11.2 |  |
| accountants in Toronto | 10 | 3 | 7 | 0 | 3 | 0 | 18.5 |  |
| software companies in Berlin | 10 | 2 | 8 | 0 | 2 | 0 | 36.0 |  |
| gyms in Sydney | 10 | 2 | 8 | 0 | 2 | 0 | 27.4 |  |
| fintech founders | 10 | 8 | 2 | 0 | 8 | 0 | 10.4 |  |
| AI startup founders | 10 | 7 | 3 | 0 | 7 | 0 | 7.0 |  |
| rust developers in Berlin | 10 | 10 | 6 | 0 | 4 | 0 | 4.5 |  |
| machine learning researchers | 10 | 10 | 0 | 0 | 10 | 0 | 5.4 |  |
| emails at stripe.com | 3 | 2 | 1 | 0 | 2 | 0 | 1.4 | sources ran out of results |
| real estate agents in Chicago | 10 | 6 | 6 | 1 | 3 | 0 | 17.9 |  |
| plumbers in Denver | 5 | 0 | 5 | 0 | 0 | 0 | 9.1 | local: degraded — overpass-api.de: network error: [Errno 101] Network is unreachable |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
