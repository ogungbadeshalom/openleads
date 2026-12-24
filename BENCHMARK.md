# OpenLeads live benchmark — v5.28.0 · 2026-12-24

13 real queries, 10 leads asked for each, run against the live public sources (no mocks).

- **Queries with results:** 12/13
- **Fill rate:** 76% of requested leads returned
- **Evidence-backed emails:** 50% (published, server-confirmed, or built from a pattern seen at that domain)
- **Junk names:** 0% of people failed the person-name check
- **Median time per query:** 16.3s

| Query | Leads | People | Found | Pattern | Guessed | Junk | Seconds | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| dentists in Austin | 10 | 7 | 3 | 0 | 7 | 0 | 26.4 |  |
| marketing agencies in Miami | 9 | 7 | 2 | 0 | 7 | 0 | 10.1 | local: degraded — overpass→nominatim (all mirrors paused after recent failures) |
| law firms in London | 4 | 1 | 3 | 0 | 1 | 0 | 11.3 | edgar: failed — www.sec.gov: HTTP 403 (rate-limited or forbidden) |
| accountants in Toronto | 7 | 6 | 1 | 0 | 6 | 0 | 20.5 | local: degraded — overpass→nominatim (all mirrors paused after recent failures) |
| software companies in Berlin | 10 | 2 | 8 | 0 | 2 | 0 | 17.7 |  |
| gyms in Sydney | 10 | 3 | 7 | 0 | 3 | 0 | 37.4 |  |
| fintech founders | 10 | 8 | 2 | 0 | 8 | 0 | 16.6 |  |
| AI startup founders | 10 | 7 | 3 | 0 | 7 | 0 | 11.4 |  |
| rust developers in Berlin | 10 | 10 | 6 | 0 | 4 | 0 | 5.0 |  |
| machine learning researchers | 0 | 0 | 0 | 0 | 0 | 0 | 16.3 | openalex: failed — api.openalex.org: HTTP 429 (rate-limited) |
| emails at stripe.com | 3 | 2 | 1 | 0 | 2 | 0 | 1.4 | sources ran out of results |
| real estate agents in Chicago | 8 | 3 | 7 | 1 | 0 | 0 | 34.6 | local: degraded — overpass.private.coffee: HTTP 504 (gateway timeout) |
| plumbers in Denver | 8 | 3 | 5 | 0 | 3 | 0 | 11.4 | local: degraded — overpass-api.de: HTTP 502 |

Reproduce: `openleads bench`. Numbers vary run to run because the sources are live.
