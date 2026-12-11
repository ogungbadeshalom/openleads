# OpenLeads live benchmark — v5.6.1 · 2026-12-11

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 13/13
- **Fill rate:** 88% of requested leads returned
- **Evidence-backed emails:** 45% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 1% of people failed the person-name check
- **Median time per query:** 14.6s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 4 | 6 | 0 | 4 | 0 | 61.0 |  |
| marketing agencies in Miami | 9 | 7 | 2 | 0 | 7 | 0 | 21.4 | local: degraded — overpass.private.coffee: JSONDecodeError: Expecting value: line 1 column 1 (char 0) |
| law firms in London | 9 | 7 | 2 | 0 | 7 | 0 | 14.6 | edgar: failed — www.sec.gov: HTTP 403 (rate-limited or forbidden) |
| accountants in Toronto | 3 | 3 | 0 | 0 | 3 | 0 | 5.0 | local: degraded — overpass→nominatim (all mirrors paused after recent failures) |
| software companies in Berlin | 10 | 2 | 8 | 0 | 2 | 0 | 21.6 |  |
| gyms in Sydney | 10 | 7 | 3 | 0 | 7 | 0 | 38.1 |  |
| fintech founders | 10 | 8 | 2 | 0 | 8 | 1 | 10.7 |  |
| AI startup founders | 10 | 6 | 4 | 0 | 6 | 0 | 5.2 |  |
| rust developers in Berlin | 10 | 10 | 6 | 0 | 4 | 0 | 2.6 |  |
| machine learning researchers | 10 | 10 | 0 | 0 | 10 | 0 | 8.4 |  |
| emails at stripe.com | 4 | 3 | 2 | 2 | 0 | 0 | 1.5 | sources ran out of results |
| real estate agents in Chicago | 10 | 7 | 5 | 1 | 4 | 0 | 14.8 |  |
| plumbers in Denver | 10 | 1 | 9 | 0 | 1 | 0 | 32.0 |  |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
