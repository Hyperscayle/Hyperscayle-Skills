# Enrichment Coverage Report

**Summary**
- Records in file: 4
- Records checked: 4
- Records flagged: 3
- Records not checked: 0
- Records that need a look: 0
- As of date: 2026-11-24
- Checks skipped: D (no last enriched column set); E (no last enriched column set)

**Flags by check**
| Check | Count |
|---|---|
| A. Missing enrichment fields | 2 |
| B. Placeholder values | 1 |
| C. Low field coverage | 4 |
| D. Stale enrichment | Skipped |
| E. Never enriched | Skipped |

## Field coverage
| Field | Filled in | Of | Coverage | Result |
|---|---|---|---|---|
| Job Title | 3 | 4 | 75% | Flag |
| Phone | 3 | 4 | 75% | Flag |
| Industry | 3 | 4 | 75% | Flag |
| Company Size | 3 | 4 | 75% | Flag |
| Country | 4 | 4 | 100% | Pass |

## Flagged records
| Row | Record | Failed checks |
|---|---|---|
| 3 | N-02 | A: missing Job Title |
| 4 | N-03 | B: placeholder in Phone (n/a) |
| 5 | N-04 | A: missing Industry, Company Size |

## Rows not checked
None.

## Rows that need a look
None.
