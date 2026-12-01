# Text Message Consent Report

**Summary**
- Rows in file: 6
- Rows checked: 5
- Rows flagged: 4
- Rows not checked: 1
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
| 2 | mia@example.com | 555-0501 | true | D: consent is 735 days old (limit 730) |
| 3 | ned@example.com | 555-0502 | (none) | A: phone on file, no consent status |
| 4 | ola@example.com | 555-0503 | true | B: marked consented, no consent date |
| 5 | pat@example.com | 555-0504 | true | C: opt-out dated 2026-05-08 but status is still consented (true) |

## Rows not checked
| Row | Why |
|---|---|
| 7 | No contact |

## Rows that need a look
None.
