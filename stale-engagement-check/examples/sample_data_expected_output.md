# Stale Engagement Report

**Summary**
- Rows in file: 30
- Rows checked: 29
- Rows flagged: 18
- Rows not checked: 1
- Rows that need a look: 4
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Gone quiet | 12 |
| B. Never engaged | 5 |
| C. Dates out of order | 2 |
| D. Quiet with no owner | 4 |
| E. Still marked active | 11 |

## Flagged rows
| Row | Contact | Last engaged | Owner | Failed checks |
|---|---|---|---|---|
| 3 | noah.bell@harbor.example | 2026-07-07 | Maya Ortiz | A: last engaged 140 days ago (limit 90); E: marked active but quiet (Active) |
| 4 | ava.cruz@northgate.example | 2026-04-28 | (none) | A: last engaged 210 days ago (limit 90); D: gone quiet and no owner; E: marked active but quiet (Nurturing) |
| 5 | liam.diaz@summit.example | (none) | Sam Reed | B: never engaged, created 260 days ago (limit 90); E: marked active but quiet (New) |
| 8 | sophia.hill@pinecrest.example | 2026-08-21 | Jo Park | A: last engaged 95 days ago (limit 90); E: marked active but quiet (Open) |
| 9 | lucas.ito@riverbend.example | 2026-08-26 | Jo Park | A: last engaged 90 days ago (limit 90) |
| 11 | ethan.kim@tidewater.example | 2026-09-25 | Lee Chan | C: last engagement is before the create date |
| 12 | isla.lopez@uplands.example | (none) | Lee Chan | B: never engaged, no create date; E: marked active but quiet (Working) |
| 13 | logan.moss@vantage.example | (none) | (none) | B: never engaged, created 150 days ago (limit 90); D: gone quiet and no owner |
| 14 | amelia.nash@westfield.example | 2026-01-28 | Ana Ruiz | A: last engaged 300 days ago (limit 90); E: marked active but quiet (In progress) |
| 18 | evelyn.reid@birch.example | 2026-07-17 | Maya Ortiz | A: last engaged 130 days ago (limit 90) |
| 21 | abigail.tate@dune.example | 2026-05-08 | (none) | A: last engaged 200 days ago (limit 90); C: last engagement is before the create date; D: gone quiet and no owner; E: marked active but quiet (Open) |
| 22 | jack.ulm@elm.example | 2026-04-18 | Sam Reed | A: last engaged 220 days ago (limit 90); E: marked active but quiet (Nurturing) |
| 23 | ella.vance@fir.example | 2026-08-16 | Jo Park | A: last engaged 100 days ago (limit 90) |
| 24 | owen.wade@gable.example | (none) | Jo Park | B: never engaged, created 90 days ago (limit 90); E: marked active but quiet (Open) |
| 26 | daniel.yoon@ivy.example | 2025-11-24 | Lee Chan | A: last engaged 365 days ago (limit 90); E: marked active but quiet (working) |
| 28 | samuel.adler@kestrel.example | 2026-05-28 | (none) | A: last engaged 180 days ago (limit 90); D: gone quiet and no owner |
| 30 | jacob.cole@maple.example | 2026-08-05 | Ana Ruiz | A: last engaged 111 days ago (limit 90) |
| 31 | zoe.dunn@nettle.example | (none) | Ana Ruiz | B: never engaged, created 500 days ago (limit 90); E: marked active but quiet (Nurturing) |

## Rows not checked
| Row | Why |
|---|---|
| 20 | No contact |

## Rows that need a look
| Row | Contact | Field | Value | What happened |
|---|---|---|---|---|
| 16 | harper.park@zenith.example | Last Engagement Date | soon | Could not read this date. Checks A to E skipped. |
| 17 | benjamin.quinn@alder.example | Last Engagement Date | 2026-12-04 | Date is after the as of date. Checks A to E skipped. |
| 18 | evelyn.reid@birch.example | Create Date | 2026-11-28 | Date is after the as of date. Checks B and C skipped. |
| 19 | henry.shaw@cedar.example | Create Date | 31/12/2026 | Could not read this date. Checks B and C skipped. |
