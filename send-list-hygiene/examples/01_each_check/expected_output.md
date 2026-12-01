# Send List Report

**Summary**
- Rows in file: 13
- Rows checked: 13
- Rows flagged: 11
- Rows not checked: 0
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Invalid email format | 3 |
| B. Duplicate | 2 |
| C. Role address | 3 |
| D. Suppressed | 4 |
| E. No first name | 2 |

## Flagged rows
| Row | Email | First name | Status | Failed checks |
|---|---|---|---|---|
| 3 | info@acme.com | Ben | active | C: role address (info) |
| 4 | bad-address | Cara | active | A: invalid email format |
| 5 | dan@acme.com | (none) | active | E: no first name |
| 6 | eve@acme.com | Eve | Unsubscribed | D: suppressed status (Unsubscribed) |
| 7 | fay@acme.com | Fay | Bounced | B: duplicate of row 8; D: suppressed status (Bounced) |
| 8 | Fay@Acme.com | Fay | active | B: duplicate of row 7 |
| 9 | gus@acme.com | Gus | true | D: suppressed status (true) |
| 10 | SALES@acme.com | Hal | active | C: role address (sales) |
| 12 | a@b | Jo | active | A: invalid email format |
| 13 | kim@acme.com; lee@acme.com | Kim | active | A: invalid email format |
| 14 | no-reply@acme.com | (none) | Unsubscribed | C: role address (no-reply); D: suppressed status (Unsubscribed); E: no first name |

## Rows not checked
None.
