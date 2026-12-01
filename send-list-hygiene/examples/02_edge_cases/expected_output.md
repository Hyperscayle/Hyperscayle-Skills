# Send List Report

**Summary**
- Rows in file: 18
- Rows checked: 16
- Rows flagged: 16
- Rows not checked: 2
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Invalid email format | 9 |
| B. Duplicate | 5 |
| C. Role address | 1 |
| D. Suppressed | 2 |
| E. No first name | 1 |

## Flagged rows
| Row | Email | First name | Status | Failed checks |
|---|---|---|---|---|
| 3 | max@acme.com | Max | active | B: duplicate of rows 4, 5 |
| 4 | max@acme.com | Max | active | B: duplicate of rows 3, 5 |
| 5 | MAX@ACME.COM | Max | active | B: duplicate of rows 3, 4 |
| 6 | bad@@acme.com | Bo | active | A: invalid email format; B: duplicate of row 7 |
| 7 | bad@@acme.com | Bo | active | A: invalid email format; B: duplicate of row 6 |
| 8 | @acme.com | Cy | active | A: invalid email format |
| 9 | pat@.acme.com | Pat | active | A: invalid email format |
| 10 | quin@acme..com | Quin | active | A: invalid email format |
| 11 | rae@acme.c | Rae | active | A: invalid email format |
| 12 | sam smith@acme.com | Sam | active | A: invalid email format |
| 13 | tia@acme.com. | Tia | active | A: invalid email format |
| 15 | vic@acme.com | Vic | Opted Out | D: suppressed status (Opted Out) |
| 16 | wes@acme.com | Wes | YES | D: suppressed status (YES) |
| 17 | xan@acme.com | (none) | active | E: no first name |
| 18 | admin@acme.com | Yan | N | C: role address (admin) |
| 19 | info@acme | Zoe | active | A: invalid email format |

## Rows not checked
| Row | Why |
|---|---|
| 2 | No email |
| 14 | No email |
