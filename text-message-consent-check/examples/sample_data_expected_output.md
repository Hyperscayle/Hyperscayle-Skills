# Text Message Consent Report

**Summary**
- Rows in file: 30
- Rows checked: 29
- Rows flagged: 10
- Rows not checked: 1
- Rows that need a look: 5
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Phone but no consent status | 2 |
| B. Consented with no date | 2 |
| C. Opted out but still consented | 3 |
| D. Old consent | 3 |
| E. Status not recognised | 2 |

## Flagged rows
| Row | Contact | Phone | Consent status | Failed checks |
|---|---|---|---|---|
| 3 | noah.bell@harbor.example | 555-1002 | Opted in | D: consent is 800 days old (limit 730) |
| 4 | ava.cruz@northgate.example | 555-1003 | (none) | A: phone on file, no consent status |
| 5 | liam.diaz@summit.example | 555-1004 | Opted in | B: marked consented, no consent date |
| 6 | emma.fox@lakeside.example | 555-1005 | Opted in | C: opt-out dated 2026-08-26 but status is still consented (Opted in) |
| 12 | isla.lopez@uplands.example | 555-1011 | Maybe | E: status not recognised (Maybe) |
| 13 | logan.moss@vantage.example | 555-1012 | (none) | A: phone on file, no consent status |
| 15 | james.owen@yardley.example | 555-1014 | Opted in | D: consent is 730 days old (limit 730) |
| 21 | abigail.tate@dune.example | 555-1020 | Opted in | C: opt-out dated 2026-01-28 but status is still consented (Opted in); D: consent is 900 days old (limit 730) |
| 26 | daniel.yoon@ivy.example | 555-1025 | Sent | E: status not recognised (Sent) |
| 28 | samuel.adler@kestrel.example | 555-1027 | Yes | B: marked consented, no consent date; C: opt-out dated 2026-11-04 but status is still consented (Yes) |

## Rows not checked
| Row | Why |
|---|---|
| 20 | No contact |

## Rows that need a look
| Row | Contact | Field | Value | What happened |
|---|---|---|---|---|
| 17 | benjamin.quinn@alder.example | SMS Consent Date | soon | Could not read this date. Checks B, C and D skipped. |
| 18 | evelyn.reid@birch.example | SMS Consent Date | 2026-11-30 | Date is after the as of date. Checks B, C and D skipped. |
| 19 | henry.shaw@cedar.example | SMS Consent Date | 31/12/2026 | Could not read this date. Checks B, C and D skipped. |
| 22 | jack.ulm@elm.example | SMS Opt Out Date | n/a | Could not read this date. Check C skipped. |
| 23 | ella.vance@fir.example | SMS Opt Out Date | 2026-12-04 | Date is after the as of date. Check C skipped. |
