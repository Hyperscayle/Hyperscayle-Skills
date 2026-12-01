# Property Cleanup Report

**Summary**
- Rows in file: 24
- Rows checked: 23
- Rows flagged: 10
- Rows not checked: 1
- Rows that need a look: 7
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Unused | 3 |
| B. Near-duplicate name | 3 |
| C. No description | 2 |
| D. Temporary-looking name | 3 |
| E. Not edited for a long time | 2 |

## Flagged rows
| Row | Property | Records with value | Failed checks |
|---|---|---|---|
| 2 | count_zero | 0 | A: no records use this property |
| 3 | count_double_zero | 00 | A: no records use this property |
| 8 | stale_365 | 5 | E: last edited 365 days ago (limit 365) |
| 12 | Region Code | 5 | B: near-duplicate of rows 13, 14 (region_code, REGION-CODE) |
| 13 | region_code | 5 | B: near-duplicate of rows 12, 14 (Region Code, REGION-CODE) |
| 14 | REGION-CODE | 5 | B: near-duplicate of rows 12, 13 (Region Code, region_code) |
| 17 | Test_Score | 5 | D: temporary-looking name (test) |
| 18 | Lead Source Old | 5 | D: temporary-looking name (old) |
| 22 | ws_desc | 5 | C: no description |
| 24 | Temp Backup | 0 | A: no records use this property; C: no description; D: temporary-looking name (temp); E: last edited 400 days ago (limit 365) |

## Rows not checked
| Row | Why |
|---|---|
| 25 | No property name |

## Rows that need a look
| Row | Property | Field | Value | What happened |
|---|---|---|---|---|
| 4 | count_negative | Records With Value | -1 | Could not read this number. Check A skipped. |
| 5 | count_comma | Records With Value | 1,200 | Could not read this number. Check A skipped. |
| 6 | count_decimal | Records With Value | 12.5 | Could not read this number. Check A skipped. |
| 10 | future_date | Last Edited | 2026-11-27 | Date is after the as of date. Check E skipped. |
| 11 | bad_date | Last Edited | 2026-02-30 | Could not read this date. Check E skipped. |
| 23 | two_bad | Records With Value | abc | Could not read this number. Check A skipped. |
| 23 | two_bad | Last Edited | not-a-date | Could not read this date. Check E skipped. |
