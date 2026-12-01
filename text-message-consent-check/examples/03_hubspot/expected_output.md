# Text Message Consent Report

**Summary**
- Rows in file: 6
- Rows checked: 6
- Rows flagged: 4
- Rows not checked: 0
- Rows that need a look: 0
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Phone but no consent status | 1 |
| B. Consented with no date | 1 |
| C. Opted out but still consented | 1 |
| D. Old consent | 1 |
| E. Status not recognised | 0 |

## Flagged rows
| Row | Contact | Phone | Consent status | Failed checks |
|---|---|---|---|---|
| 2 | amy@example.com | 555-0301 | Opted in | D: consent is 900 days old (limit 730) |
| 3 | ben@example.com | 555-0302 | (none) | A: phone on file, no consent status |
| 4 | cat@example.com | 555-0303 | Opted in | C: opt-out dated 2026-07-27 but status is still consented (Opted in) |
| 7 | fay@example.com | 555-0306 | Subscribed | B: marked consented, no consent date |

## Rows not checked
None.

## Rows that need a look
None.
