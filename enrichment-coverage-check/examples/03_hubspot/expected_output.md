# Enrichment Coverage Report

**Summary**
- Records in file: 6
- Records checked: 6
- Records flagged: 4
- Records not checked: 0
- Records that need a look: 0
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Missing enrichment fields | 3 |
| B. Placeholder values | 1 |
| C. Low field coverage | 0 |
| D. Stale enrichment | 1 |
| E. Never enriched | 1 |

## Field coverage
| Field | Filled in | Of | Coverage | Result |
|---|---|---|---|---|
| Job Title | 5 | 6 | 83% | Pass |
| Phone Number | 5 | 6 | 83% | Pass |
| Industry | 5 | 6 | 83% | Pass |
| Country/Region | 5 | 6 | 83% | Pass |
| Company Name | 6 | 6 | 100% | Pass |

## Flagged records
| Row | Record | Failed checks |
|---|---|---|
| 3 | 102 | A: missing Job Title |
| 4 | 103 | A: missing Phone Number; D: last enriched 260 days ago (limit 180) |
| 5 | 104 | B: placeholder in Industry (TBD); E: no enrichment date |
| 6 | 105 | A: missing Country/Region |

## Rows not checked
None.

## Rows that need a look
None.
