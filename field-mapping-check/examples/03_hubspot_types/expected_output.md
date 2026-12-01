# Field Mapping Check Report

**Summary**
- Rows in file: 10
- Rows checked: 10
- Rows flagged: 5
- Rows not checked: 0
- Rows that need a look: 1
- Checks skipped: None

**Flags by check**
| Check | Rows flagged |
|---|---|
| A. Source field with no target | 0 |
| B. Required target with no source | 1 |
| C. Target mapped from more than one source | 2 |
| D. Type does not convert | 1 |
| E. Source longer than target | 1 |

## Flagged rows
| Row | Source | Target | Failed checks |
|---|---|---|---|
| 3 | notes | description | E: source length 2000 is longer than target length 255 |
| 4 | lifecycle | lifecyclestage | D: source type dropdown select does not convert to target type number |
| 7 | source_a | hs_lead_source | C: target also mapped in row 8 |
| 8 | source_b | hs_lead_source | C: target also mapped in row 7 |
| 9 | (none) | hubspot_owner_id | B: required target has no source |

## Rows not checked
None.

## Rows that need a look
| Row | Source | Target | Field | Value | What happened |
|---|---|---|---|---|---|
| 10 | (none) | jobtitle | Target Required | sometimes | Could not read this value. Check B skipped. |
