# Property Cleanup Report

**Summary**
- Rows in file: 5
- Rows checked: 5
- Rows flagged: 4
- Rows not checked: 0
- Rows that need a look: 0
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Unused | 1 |
| B. Near-duplicate name | 2 |
| C. No description | 1 |
| D. Temporary-looking name | 1 |
| E. Not edited for a long time | 1 |

## Flagged rows
| Row | Property | Records with value | Failed checks |
|---|---|---|---|
| 3 | Region__c | 2300 | C: no description |
| 4 | Legacy_Rating__c | 0 | A: no records use this property; D: temporary-looking name (legacy); E: last edited 900 days ago (limit 365) |
| 5 | Annual_Revenue__c | 4100 | B: near-duplicate of row 6 (AnnualRevenue__c) |
| 6 | AnnualRevenue__c | 1800 | B: near-duplicate of row 5 (Annual_Revenue__c) |

## Rows not checked
None.

## Rows that need a look
None.
