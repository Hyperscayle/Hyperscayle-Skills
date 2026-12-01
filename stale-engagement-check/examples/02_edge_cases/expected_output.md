# Stale Engagement Report

**Summary**
- Rows in file: 20
- Rows checked: 19
- Rows flagged: 10
- Rows not checked: 1
- Rows that need a look: 7
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Gone quiet | 8 |
| B. Never engaged | 2 |
| C. Dates out of order | 1 |
| D. Quiet with no owner | 2 |
| E. Still marked active | 2 |

## Flagged rows
| Row | Contact | Last engaged | Owner | Failed checks |
|---|---|---|---|---|
| 2 | exact90@example.com | 2026-08-26 | Maya Ortiz | A: last engaged 90 days ago (limit 90) |
| 4 | never90@example.com | (none) | Sam Reed | B: never engaged, created 90 days ago (limit 90) |
| 7 | futurecreate@example.com | 2026-07-27 | Sam Reed | A: last engaged 120 days ago (limit 90) |
| 12 | padded@example.com | 2026-06-27 | Maya Ortiz | A: last engaged 150 days ago (limit 90); E: marked active but quiet (IN  Progress) |
| 15 | sameday@example.com | 2026-08-16 | Sam Reed | A: last engaged 100 days ago (limit 90) |
| 16 | backwards@example.com | 2026-05-08 | Sam Reed | A: last engaged 200 days ago (limit 90); C: last engagement is before the create date |
| 17 | nocreate@example.com | 2026-06-27 | (none) | A: last engaged 150 days ago (limit 90); D: gone quiet and no owner |
| 19 | nodates@example.com | (none) | (none) | B: never engaged, no create date; D: gone quiet and no owner |
| 20 | nostatus@example.com | 2026-05-08 | Maya Ortiz | A: last engaged 200 days ago (limit 90) |
| 21 | mixedcase@example.com | 2026-08-21 | Sam Reed | A: last engaged 95 days ago (limit 90); E: marked active but quiet (WORKING) |

## Rows not checked
| Row | Why |
|---|---|
| 13 | No contact |

## Rows that need a look
| Row | Contact | Field | Value | What happened |
|---|---|---|---|---|
| 6 | futurelast@example.com | Last Engagement Date | 2026-11-29 | Date is after the as of date. Checks A to E skipped. |
| 7 | futurecreate@example.com | Create Date | 2026-11-27 | Date is after the as of date. Checks B and C skipped. |
| 8 | badlast@example.com | Last Engagement Date | soon | Could not read this date. Checks A to E skipped. |
| 9 | badcreate@example.com | Create Date | 13/45/2026 | Could not read this date. Checks B and C skipped. |
| 10 | notrealdate@example.com | Last Engagement Date | 2026-02-30 | Could not read this date. Checks A to E skipped. |
| 11 | bothbad@example.com | Last Engagement Date | n/a | Could not read this date. Checks A to E skipped. |
| 11 | bothbad@example.com | Create Date | 2027-01-01 | Date is after the as of date. Checks B and C skipped. |
