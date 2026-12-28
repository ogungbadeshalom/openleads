# OpenLeads live benchmark — v5.28.0 · 2026-12-28

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 80% of requested leads returned
- **Evidence-backed emails:** 55% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 0% of people failed the person-name check
- **Median time per query:** 14.3s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 4 | 6 | 0 | 4 | 0 | 31.6 |  |
| marketing agencies in Miami | 9 | 7 | 2 | 0 | 7 | 0 | 12.1 | local: degraded — overpass-api.de: network error: [Errno 101] Network is unreachable |
| law firms in London | 8 | 5 | 4 | 1 | 3 | 0 | 25.6 | edgar: failed — www.sec.gov: HTTP 403 (rate-limited or forbidden) |
| accountants in Toronto | 4 | 3 | 4 | 0 | 0 | 0 | 23.3 | local: degraded — overpass→nominatim (all mirrors paused after recent failures) |
| software companies in Berlin | 10 | 0 | 10 | 0 | 0 | 0 | 31.3 |  |
| gyms in Sydney | 10 | 3 | 7 | 0 | 3 | 0 | 32.8 |  |
| fintech founders | 10 | 8 | 2 | 0 | 8 | 0 | 5.3 |  |
| AI startup founders | 10 | 7 | 4 | 0 | 6 | 0 | 6.8 |  |
| rust developers in Berlin | 10 | 10 | 6 | 0 | 4 | 0 | 4.5 |  |
| machine learning researchers | 10 | 10 | 0 | 0 | 10 | 0 | 14.3 |  |
| emails at stripe.com | 3 | 2 | 1 | 0 | 2 | 0 | 1.5 | sources ran out of results |
| real estate agents in Chicago | 5 | 0 | 5 | 0 | 0 | 0 | 35.6 | local: degraded — overpass-api.de: network error: [Errno 101] Network is unreachable |
| plumbers in Denver | 5 | 0 | 5 | 0 | 0 | 0 | 9.9 | local: degraded — overpass-api.de: network error: [Errno 101] Network is unreachable |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
