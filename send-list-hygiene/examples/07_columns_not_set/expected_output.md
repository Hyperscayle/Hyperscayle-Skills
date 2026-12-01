# Send List Report

**Summary**
- Rows in file: 6
- Rows checked: 5
- Rows flagged: 4
- Rows not checked: 1
- Checks skipped: D (no status column set); E (no first name column set)

**Flags by check**
| Check | Count |
|---|---|
| A. Invalid email format | 1 |
| B. Duplicate | 2 |
| C. Role address | 1 |
| D. Suppressed | Skipped |
| E. No first name | Skipped |

## Flagged rows
| Row | Email | First name | Status | Failed checks |
|---|---|---|---|---|
| 2 | ann@acme.com | (none) | (none) | B: duplicate of row 4 |
| 3 | info@acme.com | (none) | (none) | C: role address (info) |
| 4 | ann@acme.com | (none) | (none) | B: duplicate of row 2 |
| 6 | bad.address | (none) | (none) | A: invalid email format |

## Rows not checked
| Row | Why |
|---|---|
| 5 | No email |
