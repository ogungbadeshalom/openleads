# OpenLeads live benchmark — v5.28.0 · 2026-12-30

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 86% of requested leads returned
- **Evidence-backed emails:** 48% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 0% of people failed the person-name check
- **Median time per query:** 20.5s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 3 | 7 | 0 | 3 | 0 | 45.1 |  |
| marketing agencies in Miami | 10 | 8 | 2 | 0 | 8 | 0 | 22.0 |  |
| law firms in London | 4 | 1 | 3 | 0 | 1 | 0 | 12.5 | edgar: failed — www.sec.gov: HTTP 403 (rate-limited or forbidden) |
| accountants in Toronto | 10 | 6 | 4 | 0 | 6 | 0 | 31.5 |  |
| software companies in Berlin | 10 | 3 | 7 | 0 | 3 | 0 | 21.9 |  |
| gyms in Sydney | 10 | 3 | 7 | 0 | 3 | 0 | 30.6 |  |
| fintech founders | 10 | 8 | 2 | 0 | 8 | 0 | 13.7 |  |
| AI startup founders | 10 | 7 | 3 | 0 | 7 | 0 | 10.7 |  |
| rust developers in Berlin | 10 | 10 | 6 | 0 | 4 | 0 | 4.5 |  |
| machine learning researchers | 10 | 10 | 0 | 0 | 10 | 0 | 11.1 |  |
| emails at stripe.com | 3 | 2 | 1 | 0 | 2 | 0 | 1.4 | sources ran out of results |
| real estate agents in Chicago | 10 | 3 | 7 | 0 | 3 | 0 | 33.7 |  |
| plumbers in Denver | 5 | 0 | 5 | 0 | 0 | 0 | 20.5 | local: degraded — overpass-api.de: network error: [Errno 101] Network is unreachable |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
