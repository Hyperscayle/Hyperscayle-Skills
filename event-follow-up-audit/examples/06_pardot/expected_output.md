# Event Follow-Up Report

**Summary**
- Rows in file: 7
- Rows checked: 7
- Rows flagged: 6
- Rows not checked: 0
- Rows that need a look: 0
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. No owner | 1 |
| B. No follow-up logged | 1 |
| C. Late follow-up | 1 |
| D. Duplicate registration | 2 |
| E. No attendance status | 1 |

## Flagged rows
| Row | Attendee | Event | Owner | Failed checks |
|---|---|---|---|---|
| 3 | bo@example.com | Trade Show Booth | Ben Ortiz | B: no follow-up logged, event was 14 days ago (limit 3) |
| 4 | cy@example.com | Trade Show Booth | (none) | A: no owner |
| 5 | di@example.com | Trade Show Booth | Cara Lim | C: followed up 8 days after the event (limit 3) |
| 6 | ed@example.com | Trade Show Booth | Cara Lim | E: no attendance status |
| 7 | flo@example.com | Trade Show Booth | Ben Ortiz | D: same attendee and event as row 8 |
| 8 | flo@example.com | Trade Show Booth | Ben Ortiz | D: same attendee and event as row 7 |

## Rows not checked
None.

## Rows that need a look
None.
