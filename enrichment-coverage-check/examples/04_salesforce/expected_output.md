# Enrichment Coverage Report

**Summary**
- Records in file: 5
- Records checked: 5
- Records flagged: 3
- Records not checked: 0
- Records that need a look: 0
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Missing enrichment fields | 2 |
| B. Placeholder values | 1 |
| C. Low field coverage | 1 |
| D. Stale enrichment | 2 |
| E. Never enriched | 0 |

## Field coverage
| Field | Filled in | Of | Coverage | Result |
|---|---|---|---|---|
| Title | 4 | 5 | 80% | Pass |
| Phone | 4 | 5 | 80% | Pass |
| Department | 3 | 5 | 60% | Flag |
| Mailing Country | 5 | 5 | 100% | Pass |
| Account Name | 4 | 5 | 80% | Pass |

## Flagged records
| Row | Record | Failed checks |
|---|---|---|
| 3 | 003A02 | A: missing Title, Phone, Department; D: last enriched 300 days ago (limit 180) |
| 4 | 003A03 | B: placeholder in Department (Unknown) |
| 5 | 003A04 | A: missing Account Name; D: last enriched 181 days ago (limit 180) |

## Rows not checked
None.

## Rows that need a look
None.
