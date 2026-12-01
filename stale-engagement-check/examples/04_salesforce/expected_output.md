# Stale Engagement Report

**Summary**
- Rows in file: 6
- Rows checked: 6
- Rows flagged: 4
- Rows not checked: 0
- Rows that need a look: 1
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Gone quiet | 2 |
| B. Never engaged | 1 |
| C. Dates out of order | 1 |
| D. Quiet with no owner | 1 |
| E. Still marked active | 2 |

## Flagged rows
| Row | Contact | Last engaged | Owner | Failed checks |
|---|---|---|---|---|
| 2 | gus@example.com | 2026-08-15 | Jo Park | A: last engaged 101 days ago (limit 90); E: marked active but quiet (Working) |
| 3 | hal@example.com | 2026-01-28 | (none) | A: last engaged 300 days ago (limit 90); D: gone quiet and no owner |
| 4 | ida@example.com | (none) | Jo Park | B: never engaged, created 200 days ago (limit 90); E: marked active but quiet (Working) |
| 6 | kai@example.com | 2026-09-25 | Lee Chan | C: last engagement is before the create date |

## Rows not checked
None.

## Rows that need a look
| Row | Contact | Field | Value | What happened |
|---|---|---|---|---|
| 7 | lou@example.com | Last Activity | 2027-03-01 | Date is after the as of date. Checks A to E skipped. |
