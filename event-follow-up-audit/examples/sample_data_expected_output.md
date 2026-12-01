# Event Follow-Up Report

**Summary**
- Rows in file: 30
- Rows checked: 29
- Rows flagged: 14
- Rows not checked: 1
- Rows that need a look: 3
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. No owner | 3 |
| B. No follow-up logged | 3 |
| C. Late follow-up | 3 |
| D. Duplicate registration | 4 |
| E. No attendance status | 2 |

## Flagged rows
| Row | Attendee | Event | Owner | Failed checks |
|---|---|---|---|---|
| 3 | ben.hale@example.com | Fall Pipeline Webinar | Ben Ortiz | D: same attendee and event as row 31 |
| 4 | cora.diaz@example.com | Fall Pipeline Webinar | Cara Lim | B: no follow-up logged, event was 12 days ago (limit 3) |
| 6 | eli.park@example.com | Fall Pipeline Webinar | (none) | A: no owner |
| 7 | fran.ito@example.com | Fall Pipeline Webinar | Dana Webb | C: followed up 8 days after the event (limit 3) |
| 10 | ian.moss@example.com | Fall Pipeline Webinar | Ben Ortiz | E: no attendance status |
| 13 | lia.fox@example.com | RevOps Roundtable | Cara Lim | B: no follow-up logged, event was 6 days ago (limit 3); D: same attendee and event as row 14 |
| 14 | lia.fox@example.com | RevOps Roundtable | Cara Lim | D: same attendee and event as row 13 |
| 16 | nell.ray@example.com | RevOps Roundtable | (none) | A: no owner |
| 18 | pia.lund@example.com | Partner Summit | Ben Ortiz | B: no follow-up logged, event was 35 days ago (limit 3) |
| 19 | quin.bay@example.com | Partner Summit | Cara Lim | C: followed up 13 days after the event (limit 3) |
| 22 | tess.vale@example.com | Partner Summit | Dana Webb | C: followed up 4 days after the event (limit 3) |
| 24 | vic.holt@example.com | Year-End Briefing | (none) | A: no owner |
| 25 | will.pace@example.com | Year-End Briefing | Cara Lim | E: no attendance status |
| 31 | ben.hale@example.com | Fall Pipeline Webinar | Ben Ortiz | D: same attendee and event as row 3 |

## Rows not checked
| Row | Why |
|---|---|
| 29 | No contact |

## Rows that need a look
| Row | Attendee | Field | Value | What happened |
|---|---|---|---|---|
| 26 | xena.ross@example.com | First Follow-Up | 2026-11-30 | Date is after the as of date. Checks B and C skipped. |
| 27 | yuri.kim@example.com | Attendance | Maybe | Value not recognised. Checks B and C skipped. |
| 28 | zed.moon@example.com | Event Date | tbd | Could not read this date. Checks B and C skipped. |
