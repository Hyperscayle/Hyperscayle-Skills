# Send List Report

**Summary**
- Rows in file: 7
- Rows checked: 7
- Rows flagged: 6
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
| 3 | help@umbrella.com | Hal | 0 | C: role address (help) |
| 4 | ned@umbrella.com | Ned | 1 | D: suppressed status (1) |
| 5 | olga@umbrella.com | (none) | 0 | E: no first name |
| 6 | quinn@umbrella.com | Quinn | 0 | B: duplicate of row 7 |
| 7 | quinn@umbrella.com | Quinn | 1 | B: duplicate of row 6; D: suppressed status (1) |
| 8 | rudy@umbrella.c | Rudy | 0 | A: invalid email format |

## Rows not checked
None.
