# Text Message Consent Report

**Summary**
- Rows in file: 6
- Rows checked: 6
- Rows flagged: 3
- Rows not checked: 0
- Rows that need a look: 1
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Phone but no consent status | 1 |
| B. Consented with no date | 0 |
| C. Opted out but still consented | 1 |
| D. Old consent | 1 |
| E. Status not recognised | 0 |

## Flagged rows
| Row | Contact | Phone | Consent status | Failed checks |
|---|---|---|---|---|
| 2 | gus@example.com | 555-0401 | Yes | D: consent is 800 days old (limit 730) |
| 3 | hal@example.com | 555-0402 | (none) | A: phone on file, no consent status |
| 4 | ida@example.com | 555-0403 | Yes | C: opt-out dated 2026-08-16 but status is still consented (Yes) |

## Rows not checked
None.

## Rows that need a look
| Row | Contact | Field | Value | What happened |
|---|---|---|---|---|
| 7 | lou@example.com | SMS Consent Date | 2027-03-01 | Date is after the as of date. Checks B, C and D skipped. |
