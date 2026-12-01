# Property Cleanup Report

**Summary**
- Rows in file: 10
- Rows checked: 9
- Rows flagged: 7
- Rows not checked: 1
- Rows that need a look: 0
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Unused | 2 |
| B. Near-duplicate name | 2 |
| C. No description | 2 |
| D. Temporary-looking name | 2 |
| E. Not edited for a long time | 2 |

## Flagged rows
| Row | Property | Records with value | Failed checks |
|---|---|---|---|
| 3 | industry_type | 0 | A: no records use this property |
| 4 | job_title | 800 | B: near-duplicate of row 5 (Job Title) |
| 5 | Job Title | 640 | B: near-duplicate of row 4 (job_title) |
| 6 | renewal_notes | 120 | C: no description |
| 7 | test_field_1 | 15 | D: temporary-looking name (test) |
| 8 | fax_number | 30 | E: last edited 500 days ago (limit 365) |
| 9 | lead_source_old | 0 | A: no records use this property; C: no description; D: temporary-looking name (old); E: last edited 700 days ago (limit 365) |

## Rows not checked
| Row | Why |
|---|---|
| 10 | No property name |

## Rows that need a look
None.
