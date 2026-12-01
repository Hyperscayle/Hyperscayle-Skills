# Field Mapping Check Report

**Summary**
- Rows in file: 12
- Rows checked: 12
- Rows flagged: 7
- Rows not checked: 0
- Rows that need a look: 0
- Checks skipped: None

**Flags by check**
| Check | Rows flagged |
|---|---|
| A. Source field with no target | 1 |
| B. Required target with no source | 1 |
| C. Target mapped from more than one source | 2 |
| D. Type does not convert | 2 |
| E. Source longer than target | 2 |

## Flagged rows
| Row | Source | Target | Failed checks |
|---|---|---|---|
| 3 | Phone | phone | E: source length 40 is longer than target length 20 |
| 5 | Website | (none) | A: source field has no target |
| 6 | (none) | account_id | B: required target has no source |
| 8 | Email | email | C: target also mapped in row 9 |
| 9 | Work Email | email | C: target also mapped in row 8 |
| 11 | Is Active | is_active | D: source type boolean does not convert to target type number |
| 12 | Notes | description | D: source type long text does not convert to target type picklist; E: source length 5000 is longer than target length 255 |

## Rows not checked
None.

## Rows that need a look
None.
