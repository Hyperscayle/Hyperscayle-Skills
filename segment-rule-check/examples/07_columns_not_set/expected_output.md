# Segment Rule Report

**Summary**
- Rows in file: 6
- Rows checked: 5
- Rows flagged: 4
- Rows not checked: 1
- Rows that need a look: 0
- As of date: 2026-11-24
- Checks skipped: A (no owner column set); B (no rule column set); D (no rule column set); E (no member count column set); F (no last edited column set)

**Flags by check**
| Check | Count |
|---|---|
| A. No owner | Skipped |
| B. No rule | Skipped |
| C. Duplicate segment name | 4 |
| D. Duplicate rule | Skipped |
| E. No members | Skipped |
| F. Not edited recently | Skipped |

## Flagged rows
| Row | Segment | Owner | Failed checks |
|---|---|---|---|
| 2 | Active Customers | (none) | C: same name as row 4 |
| 3 | Trial Users | (none) | C: same name as row 5 |
| 4 | Active Customers | (none) | C: same name as row 2 |
| 5 | trial  users | (none) | C: same name as row 3 |

## Rows not checked
| Row | Why |
|---|---|
| 7 | No segment name |

## Rows that need a look
None.
