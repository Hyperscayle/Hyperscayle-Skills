# Event Follow-Up Report

**Summary**
- Rows in file: 18
- Rows checked: 17
- Rows flagged: 6
- Rows not checked: 1
- Rows that need a look: 6
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. No owner | 0 |
| B. No follow-up logged | 1 |
| C. Late follow-up | 1 |
| D. Duplicate registration | 4 |
| E. No attendance status | 0 |

## Flagged rows
| Row | Attendee | Event | Owner | Failed checks |
|---|---|---|---|---|
| 3 | bob@example.com | Autumn Summit | Ben Ortiz | C: followed up 4 days after the event (limit 3) |
| 5 | dan@example.com | Autumn Summit | Cara Lim | B: no follow-up logged, event was 4 days ago (limit 3) |
| 14 | lee@example.com | (none) | Ben Ortiz | D: same attendee and event as row 15 |
| 15 | lee@example.com | (none) | Ben Ortiz | D: same attendee and event as row 14 |
| 16 | MAX@Example.com | Autumn  Summit | Ben Ortiz | D: same attendee and event as row 17 |
| 17 | max@example.com | autumn summit | Ben Ortiz | D: same attendee and event as row 16 |

## Rows not checked
| Row | Why |
|---|---|
| 13 | No contact |

## Rows that need a look
| Row | Attendee | Field | Value | What happened |
|---|---|---|---|---|
| 7 | fay@example.com | Attendance | Maybe | Value not recognised. Checks B and C skipped. |
| 8 | gil@example.com | Event Date | soon | Could not read this date. Checks B and C skipped. |
| 9 | hui@example.com | First Follow-Up | sent | Could not read this date. Checks B and C skipped. |
| 10 | ivy@example.com | First Follow-Up | 2026-12-01 | Date is after the as of date. Checks B and C skipped. |
| 11 | jon@example.com | First Follow-Up | 2026-11-08 | Date is before the event date. Checks B and C skipped. |
| 19 | oz@example.com | Event Date | 2026-02-30 | Could not read this date. Checks B and C skipped. |
