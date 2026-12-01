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
| 2 | ray@example.com | 2026-05-28 | Lee Chan | A: last engaged 180 days ago (limit 90); E: marked active but quiet (Active) |
| 3 | sue@example.com | 2026-03-09 | (none) | A: last engaged 260 days ago (limit 90); D: gone quiet and no owner |
| 4 | ted@example.com | (none) | Lee Chan | B: never engaged, no create date; E: marked active but quiet (Active) |
| 7 | wes@example.com | 2026-11-04 | Lee Chan | C: last engagement is before the create date |

## Rows not checked
None.

## Rows that need a look
| Row | Contact | Field | Value | What happened |
|---|---|---|---|---|
| 6 | vic@example.com | Last Activity | yesterday | Could not read this date. Checks A to E skipped. |
