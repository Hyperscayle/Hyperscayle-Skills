# Send List Report

**Summary**
- Rows in file: 6
- Rows checked: 6
- Rows flagged: 5
- Rows not checked: 0
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Invalid email format | 1 |
| B. Duplicate | 2 |
| C. Role address | 1 |
| D. Suppressed | 2 |
| E. No first name | 1 |

## Flagged rows
| Row | Email | First name | Status | Failed checks |
|---|---|---|---|---|
| 3 | support@initech.com | (none) | No | C: role address (support); E: no first name |
| 4 | karl@initech.com | Karl | Yes | D: suppressed status (Yes) |
| 5 | kurt@initech.com | Kurt | No | B: duplicate of row 6 |
| 6 | kurt@initech.com | Kurt | Yes | B: duplicate of row 5; D: suppressed status (Yes) |
| 7 | lou@initech.com, mo@initech.com | Lou | No | A: invalid email format |

## Rows not checked
None.
