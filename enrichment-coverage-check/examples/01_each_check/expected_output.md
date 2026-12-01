# Enrichment Coverage Report

**Summary**
- Records in file: 10
- Records checked: 9
- Records flagged: 5
- Records not checked: 1
- Records that need a look: 2
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Missing enrichment fields | 2 |
| B. Placeholder values | 2 |
| C. Low field coverage | 1 |
| D. Stale enrichment | 2 |
| E. Never enriched | 1 |

## Field coverage
| Field | Filled in | Of | Coverage | Result |
|---|---|---|---|---|
| Job Title | 8 | 9 | 88% | Pass |
| Phone | 7 | 9 | 77% | Flag |
| Industry | 8 | 9 | 88% | Pass |
| Company Size | 8 | 9 | 88% | Pass |
| Country | 9 | 9 | 100% | Pass |

## Flagged records
| Row | Record | Failed checks |
|---|---|---|
| 3 | R-1002 | A: missing Phone |
| 4 | R-1003 | B: placeholder in Industry (n/a) |
| 5 | R-1004 | D: last enriched 200 days ago (limit 180) |
| 6 | R-1005 | E: no enrichment date |
| 7 | R-1006 | A: missing Job Title, Phone; B: placeholder in Company Size (Unknown); D: last enriched 400 days ago (limit 180) |

## Rows not checked
| Row | Why |
|---|---|
| 8 | No record value |

## Rows that need a look
| Row | Record | Field | Value | What happened |
|---|---|---|---|---|
| 9 | R-1008 | Last Enriched | last week | Could not read this date. Checks D and E skipped. |
| 10 | R-1009 | Last Enriched | 2026-11-29 | Date is after the as of date. Checks D and E skipped. |
