# Segment Rule Report

**Summary**
- Rows in file: 7
- Rows checked: 7
- Rows flagged: 6
- Rows not checked: 0
- Rows that need a look: 1
- As of date: 2026-11-24
- Checks skipped: E (no member count column set)

**Flags by check**
| Check | Count |
|---|---|
| A. No owner | 1 |
| B. No rule | 1 |
| C. Duplicate segment name | 0 |
| D. Duplicate rule | 2 |
| E. No members | Skipped |
| F. Not edited recently | 2 |

## Flagged rows
| Row | Segment | Owner | Failed checks |
|---|---|---|---|
| 2 | All Open Opportunities | Ana Cruz | D: same rule as row 5 |
| 3 | My Hot Leads | (none) | A: no owner |
| 4 | Stale Accounts | Ben Ortiz | B: no rule |
| 5 | Open Opps | Ben Ortiz | D: same rule as row 2 |
| 6 | Renewals Next Quarter | Cara Lim | F: last edited 2024-12-01, 723 days ago (limit 365) |
| 7 | Partner Contacts | Cara Lim | F: no edit date logged |

## Rows not checked
None.

## Rows that need a look
| Row | Segment | Field | Value | What happened |
|---|---|---|---|---|
| 8 | Pipeline Review | Last Modified Date | 2027-01-05 | Date is after the as of date. Check F skipped. |
