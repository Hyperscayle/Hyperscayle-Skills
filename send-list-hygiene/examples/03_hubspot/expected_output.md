# Send List Report

**Summary**
- Rows in file: 7
- Rows checked: 6
- Rows flagged: 5
- Rows not checked: 1
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Invalid email format | 1 |
| B. Duplicate | 2 |
| C. Role address | 1 |
| D. Suppressed | 1 |
| E. No first name | 1 |

## Flagged rows
| Row | Email | First name | Status | Failed checks |
|---|---|---|---|---|
| 3 | info@northwind.com | (none) | false | C: role address (info); E: no first name |
| 4 | omar@northwind.com | Omar | true | D: suppressed status (true) |
| 5 | nina@northwind.com | Nina | false | B: duplicate of row 6 |
| 6 | Nina@Northwind.com | Nina | false | B: duplicate of row 5 |
| 7 | raj@northwind | Raj | false | A: invalid email format |

## Rows not checked
| Row | Why |
|---|---|
| 8 | No email |
