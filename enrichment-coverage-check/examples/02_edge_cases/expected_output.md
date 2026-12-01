# Enrichment Coverage Report

**Summary**
- Records in file: 17
- Records checked: 15
- Records flagged: 10
- Records not checked: 2
- Records that need a look: 3
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Missing enrichment fields | 2 |
| B. Placeholder values | 5 |
| C. Low field coverage | 1 |
| D. Stale enrichment | 2 |
| E. Never enriched | 2 |

## Field coverage
| Field | Filled in | Of | Coverage | Result |
|---|---|---|---|---|
| Job Title | 14 | 15 | 93% | Pass |
| Phone | 13 | 15 | 86% | Pass |
| Industry | 11 | 15 | 73% | Flag |
| Company Size | 15 | 15 | 100% | Pass |
| Country | 12 | 15 | 80% | Pass |

## Flagged records
| Row | Record | Failed checks |
|---|---|---|
| 2 | E-01 | D: last enriched 180 days ago (limit 180) |
| 4 | E-03 | B: placeholder in Industry (n/a) |
| 5 | E-04 | B: placeholder in Country (N/A) |
| 6 | E-05 | B: placeholder in Phone (-), Industry (?) |
| 7 | E-06 | B: placeholder in Job Title (None), Phone (NA) |
| 8 | E-07 | A: missing Industry, Country |
| 9 | E-08 | A: missing Country; E: no enrichment date |
| 10 | E-09 | B: placeholder in Industry (null) |
| 14 | E-13 | E: no enrichment date |
| 15 | E-14 | D: last enriched 365 days ago (limit 180) |

## Rows not checked
| Row | Why |
|---|---|
| 17 | No record value |
| 18 | No record value |

## Rows that need a look
| Row | Record | Field | Value | What happened |
|---|---|---|---|---|
| 11 | E-10 | Last Enriched | 2026-02-30 | Could not read this date. Checks D and E skipped. |
| 12 | E-11 | Last Enriched | 11/24/2026 | Could not read this date. Checks D and E skipped. |
| 13 | E-12 | Last Enriched | 2026-11-25 | Date is after the as of date. Checks D and E skipped. |
