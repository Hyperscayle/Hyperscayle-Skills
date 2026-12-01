# Field Mapping Check Report

**Summary**
- Rows in file: 32
- Rows checked: 31
- Rows flagged: 10
- Rows not checked: 1
- Rows that need a look: 2
- Checks skipped: None

**Flags by check**
| Check | Rows flagged |
|---|---|
| A. Source field with no target | 2 |
| B. Required target with no source | 1 |
| C. Target mapped from more than one source | 2 |
| D. Type does not convert | 1 |
| E. Source longer than target | 4 |

## Flagged rows
| Row | Source | Target | Failed checks |
|---|---|---|---|
| 7 | Website | website | E: source length 2048 is longer than target length 255 |
| 8 | Phone | phone | E: source length 40 is longer than target length 20 |
| 9 | Fax | (none) | A: source field has no target |
| 13 | Billing Zip | billing_zip | E: source length 20 is longer than target length 10 |
| 14 | Description | description | E: source length 32000 is longer than target length 255 |
| 18 | Rating | rating | D: source type picklist does not convert to target type number |
| 21 | Work Email | email | C: target also mapped in row 22 |
| 22 | Personal Email | email | C: target also mapped in row 21 |
| 30 | Notes | (none) | A: source field has no target |
| 31 | (none) | account_id | B: required target has no source |

## Rows not checked
| Row | Why |
|---|---|
| 33 | No source or target |

## Rows that need a look
| Row | Source | Target | Field | Value | What happened |
|---|---|---|---|---|---|
| 26 | Segment | segment | Target Max Length | TBD | Could not read this length. Check E skipped. |
| 27 | Tier | tier | Source Type | gold | Type is not in the types list. Check D skipped. |
