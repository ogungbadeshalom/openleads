# OpenLeads live benchmark — v5.6.1 · 2026-12-02

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 91% of requested leads returned
- **Evidence-backed emails:** 55% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 2% of people failed the person-name check
- **Median time per query:** 14.4s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 3 | 7 | 0 | 3 | 0 | 28.1 |  |
| marketing agencies in Miami | 9 | 7 | 2 | 0 | 7 | 0 | 20.9 | local: degraded — overpass-api.de: network error: [Errno 101] Network is unreachable |
| law firms in London | 10 | 7 | 3 | 0 | 7 | 0 | 22.5 |  |
| accountants in Toronto | 7 | 6 | 1 | 0 | 6 | 0 | 19.0 | local: degraded — overpass→nominatim (all mirrors paused after recent failures) |
| software companies in Berlin | 10 | 2 | 8 | 0 | 2 | 0 | 13.5 |  |
| gyms in Sydney | 10 | 0 | 10 | 0 | 0 | 0 | 30.3 |  |
| fintech founders | 10 | 9 | 1 | 0 | 9 | 1 | 9.0 |  |
| AI startup founders | 10 | 5 | 5 | 0 | 5 | 0 | 5.2 |  |
| rust developers in Berlin | 10 | 10 | 7 | 0 | 3 | 0 | 2.4 |  |
| machine learning researchers | 10 | 10 | 0 | 0 | 10 | 0 | 6.9 |  |
| emails at stripe.com | 4 | 3 | 2 | 2 | 0 | 0 | 1.5 | sources ran out of results |
| real estate agents in Chicago | 8 | 3 | 7 | 1 | 0 | 0 | 14.4 | local: degraded — overpass-api.de: network error: [Errno 101] Network is unreachable |
| plumbers in Denver | 10 | 1 | 9 | 0 | 1 | 0 | 40.1 |  |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
