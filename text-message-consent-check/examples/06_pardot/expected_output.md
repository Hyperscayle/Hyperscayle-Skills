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
| 2 | ray@example.com | 555-0601 | Granted | D: consent is 1000 days old (limit 730) |
| 3 | sue@example.com | 555-0602 | (none) | A: phone on file, no consent status |
| 4 | ted@example.com | 555-0603 | Granted | C: opt-out dated 2026-11-14 but status is still consented (Granted) |

## Rows not checked
None.

## Rows that need a look
| Row | Contact | Field | Value | What happened |
|---|---|---|---|---|
| 6 | vic@example.com | SMS Consent Date | yesterday | Could not read this date. Checks B, C and D skipped. |
