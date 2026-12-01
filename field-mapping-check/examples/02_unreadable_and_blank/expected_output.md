# Field Mapping Check Report

**Summary**
- Rows in file: 17
- Rows checked: 15
- Rows flagged: 4
- Rows not checked: 2
- Rows that need a look: 7
- Checks skipped: None

**Flags by check**
| Check | Rows flagged |
|---|---|
| A. Source field with no target | 1 |
| B. Required target with no source | 0 |
| C. Target mapped from more than one source | 2 |
| D. Type does not convert | 1 |
| E. Source longer than target | 1 |

## Flagged rows
| Row | Source | Target | Failed checks |
|---|---|---|---|
| 4 | Fax | fax | C: target also mapped in row 13 |
| 12 | Industry | industry | D: source type picklist does not convert to target type number |
| 13 | Fax Number | Fax | C: target also mapped in row 4; E: source length 60 is longer than target length 20 |
| 14 | Source Only | (none) | A: source field has no target |

## Rows not checked
| Row | Why |
|---|---|
| 8 | No source or target |
| 16 | No source or target |

## Rows that need a look
| Row | Source | Target | Field | Value | What happened |
|---|---|---|---|---|---|
| 3 | Website | website | Target Max Length | 2,048 | Could not read this length. Check E skipped. |
| 4 | Fax | fax | Source Max Length | 40 chars | Could not read this length. Check E skipped. |
| 5 | Score | score | Source Type | integer | Type is not in the types list. Check D skipped. |
| 6 | Tier | tier | Source Type | gold | Type is not in the types list. Check D skipped. |
| 6 | Tier | tier | Target Type | silver | Type is not in the types list. Check D skipped. |
| 9 | (none) | legacy_id | Target Required | maybe | Could not read this value. Check B skipped. |
| 17 | Zip | zip | Source Max Length | 10.5 | Could not read this length. Check E skipped. |
