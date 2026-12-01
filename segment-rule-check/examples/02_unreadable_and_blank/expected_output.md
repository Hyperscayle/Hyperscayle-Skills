# Segment Rule Report

**Summary**
- Rows in file: 14
- Rows checked: 13
- Rows flagged: 3
- Rows not checked: 1
- Rows that need a look: 9
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. No owner | 1 |
| B. No rule | 1 |
| C. Duplicate segment name | 0 |
| D. Duplicate rule | 0 |
| E. No members | 0 |
| F. Not edited recently | 1 |

## Flagged rows
| Row | Segment | Owner | Failed checks |
|---|---|---|---|
| 8 | Date Blank | Ana Cruz | F: no edit date logged |
| 12 | Both Bad | (none) | A: no owner |
| 14 | Type Other | Ana Cruz | B: no rule |

## Rows not checked
| Row | Why |
|---|---|
| 13 | No segment name |

## Rows that need a look
| Row | Segment | Field | Value | What happened |
|---|---|---|---|---|
| 3 | Member NA | Member Count | n/a | Could not read this number. Check E skipped. |
| 4 | Member Comma | Member Count | 1,200 | Could not read this number. Check E skipped. |
| 5 | Member Negative | Member Count | -5 | Could not read this number. Check E skipped. |
| 6 | Member Decimal | Member Count | 12.5 | Could not read this number. Check E skipped. |
| 9 | Date Bad Format | Last Edited | 31/12/2026 | Could not read this date. Check F skipped. |
| 10 | Date Not Real | Last Edited | 2026-02-30 | Could not read this date. Check F skipped. |
| 11 | Date Future | Last Edited | 2026-12-01 | Date is after the as of date. Check F skipped. |
| 12 | Both Bad | Last Edited | 2026-13-01 | Could not read this date. Check F skipped. |
| 12 | Both Bad | Member Count | abc | Could not read this number. Check E skipped. |
