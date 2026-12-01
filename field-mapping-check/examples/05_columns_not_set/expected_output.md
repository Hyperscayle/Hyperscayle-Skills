# Field Mapping Check Report

**Summary**
- Rows in file: 7
- Rows checked: 6
- Rows flagged: 3
- Rows not checked: 1
- Rows that need a look: 0
- Checks skipped: B (no required column set); D (no type columns set); E (no length columns set)

**Flags by check**
| Check | Rows flagged |
|---|---|
| A. Source field with no target | 1 |
| B. Required target with no source | Skipped |
| C. Target mapped from more than one source | 2 |
| D. Type does not convert | Skipped |
| E. Source longer than target | Skipped |

## Flagged rows
| Row | Source | Target | Failed checks |
|---|---|---|---|
| 3 | Website | (none) | A: source field has no target |
| 5 | Email | Email | C: target also mapped in row 6 |
| 6 | Work Email | email | C: target also mapped in row 5 |

## Rows not checked
| Row | Why |
|---|---|
| 7 | No source or target |

## Rows that need a look
None.
