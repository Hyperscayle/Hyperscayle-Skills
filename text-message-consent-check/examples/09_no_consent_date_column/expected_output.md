# Text Message Consent Report

**Summary**
- Rows in file: 6
- Rows checked: 6
- Rows flagged: 3
- Rows not checked: 0
- Rows that need a look: 1
- As of date: 2026-11-24
- Checks skipped: B (no consent date column set); D (no consent date column set)

**Flags by check**
| Check | Count |
|---|---|
| A. Phone but no consent status | 1 |
| B. Consented with no date | Skipped |
| C. Opted out but still consented | 1 |
| D. Old consent | Skipped |
| E. Status not recognised | 1 |

## Flagged rows
| Row | Contact | Phone | Consent status | Failed checks |
|---|---|---|---|---|
| 2 | dee@example.com | 555-0901 | Opted in | C: opt-out dated 2026-10-05 but status is still consented (Opted in) |
| 6 | hux@example.com | 555-0905 | (none) | A: phone on file, no consent status |
| 7 | ivo@example.com | 555-0906 | Maybe | E: status not recognised (Maybe) |

## Rows not checked
None.

## Rows that need a look
| Row | Contact | Field | Value | What happened |
|---|---|---|---|---|
| 5 | gia@example.com | SMS Opt Out Date | soon | Could not read this date. Check C skipped. |
