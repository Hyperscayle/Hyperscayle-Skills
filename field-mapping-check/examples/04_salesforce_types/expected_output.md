# Field Mapping Check Report

**Summary**
- Rows in file: 12
- Rows checked: 12
- Rows flagged: 7
- Rows not checked: 0
- Rows that need a look: 1
- Checks skipped: None

**Flags by check**
| Check | Rows flagged |
|---|---|
| A. Source field with no target | 0 |
| B. Required target with no source | 1 |
| C. Target mapped from more than one source | 2 |
| D. Type does not convert | 2 |
| E. Source longer than target | 2 |

## Flagged rows
| Row | Source | Target | Failed checks |
|---|---|---|---|
| 3 | Notes | Description | E: source length 5000 is longer than target length 255 |
| 5 | Email | Email | E: source length 80 is longer than target length 40 |
| 7 | Active | IsActive__c | D: source type Checkbox does not convert to target type Date |
| 8 | Stage | StageName | D: source type Picklist does not convert to target type Date/Time |
| 10 | Web1 | Website | C: target also mapped in row 11 |
| 11 | Web2 | Website | C: target also mapped in row 10 |
| 12 | (none) | OwnerId | B: required target has no source |

## Rows not checked
None.

## Rows that need a look
| Row | Source | Target | Field | Value | What happened |
|---|---|---|---|---|---|
| 13 | Misc | Misc__c | Source Data Type | Rich Text | Type is not in the types list. Check D skipped. |
