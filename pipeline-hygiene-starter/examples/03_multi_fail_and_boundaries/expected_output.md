# Pipeline Hygiene Report

As of 2026-11-24

**Summary**
- Rows in file: 9
- Closed deals skipped: 0
- Open deals reviewed: 8
- Deals flagged: 6
- Rows that need a look: 1

**Flags by check**
| Check | Deals flagged |
|---|---|
| A. Close date in the past | 2 |
| B. No activity in 14+ days | 2 |
| C. Missing amount or close date | 1 |
| D. Late stage, no contacts | 3 |
| E. Close date moved more than 2 times | 2 |

## Flagged deals by owner

### Dev Patel (5 of 6 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Summit Glass | Contract Sent | A: close date 2026-10-15; B: no activity in 54 days; C: amount is 0; D: late stage, 0 contacts; E: close date moved 3 times |
| Tide Analytics | Qualified To Buy | B: no activity in 14 days |
| Umber Tile | Qualified To Buy | A: close date 2026-11-23 |
| Vale Partners | Decision Maker Bought-In | D: late stage, 0 contacts |
| Zinc Mobile | contract sent | D: late stage, 0 contacts |

### (No owner) (1 of 2 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Yarrow Farms | Contract Sent | E: close date moved 4 times |

## Rows that need a look
| Row | Deal | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 10 | Arbor Cloud | Dev Patel | Deal Stage | (blank) | Could not tell if this deal is open or closed. No checks run. |
