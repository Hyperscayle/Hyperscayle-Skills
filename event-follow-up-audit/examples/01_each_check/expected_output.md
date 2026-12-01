# Event Follow-Up Report

**Summary**
- Rows in file: 9
- Rows checked: 9
- Rows flagged: 7
- Rows not checked: 0
- Rows that need a look: 0
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. No owner | 2 |
| B. No follow-up logged | 1 |
| C. Late follow-up | 1 |
| D. Duplicate registration | 2 |
| E. No attendance status | 1 |

## Flagged rows
| Row | Attendee | Event | Owner | Failed checks |
|---|---|---|---|---|
| 3 | bo@example.com | Spring Webinar | Ben Ortiz | B: no follow-up logged, event was 14 days ago (limit 3) |
| 4 | cy@example.com | Spring Webinar | (none) | A: no owner |
| 5 | di@example.com | Spring Webinar | Cara Lim | C: followed up 8 days after the event (limit 3) |
| 6 | ed@example.com | Spring Webinar | Cara Lim | E: no attendance status |
| 7 | flo@example.com | Spring Webinar | Ben Ortiz | D: same attendee and event as row 8 |
| 8 | flo@example.com | Spring Webinar | Ben Ortiz | D: same attendee and event as row 7 |
| 10 | hal@example.com | Spring Webinar | (none) | A: no owner |

## Rows not checked
None.

## Rows that need a look
None.
