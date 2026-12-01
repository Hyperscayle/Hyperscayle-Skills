# Deal Velocity Report

As of 2026-11-24

**Summary**
- Rows in file: 12
- Closed deals skipped: 1
- Open deals reviewed: 9
- Deals flagged: 6
- Rows that need a look: 5

**Flags by check**
| Check | Deals flagged |
|---|---|
| A. Stuck in current stage | 5 |
| B. Open more than 90 days | 2 |
| C. Slow earlier stage | 0 |
| D. Dates out of order | 0 |
| E. Missing entry date for current stage | 1 |

**Days in each completed stage**
Completed stages of open deals, measured from the entry date of the stage to the entry date of the next stage.

| Stage | Deals measured | Average days | Longest | Limit |
|---|---|---|---|---|
| Qualified | 3 | 11 | 14 | 14 |
| Discovery | 2 | 6 | 10 | 21 |
| Proposal | 0 | n/a | n/a | 21 |

## Flagged deals by owner

### Dana Cole (2 of 4 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| (No name, row 2) | Proposal | A: 24 days in Proposal |
| Lambda | Qualified | E: no entry date for Qualified |

### Eli Park (2 of 2 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Beta | Discovery | A: 101 days in Discovery; B: open 115 days |
| Gamma | Proposal | A: 54 days in Proposal; B: open 113 days |

### Fay Reed (1 of 2 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Delta | Discovery | A: 23 days in Discovery |

### (No owner) (1 of 1 open deal flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Alpha | Qualified | A: 35 days in Qualified |

## Rows that need a look
| Row | Deal | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 5 | Gamma | Eli Park | Date Entered Discovery | 46300 | Could not read this date. Treated as unknown. |
| 6 | Delta | Fay Reed | Date Entered Qualified | Q1 2027 | Could not read this date. Treated as unknown. |
| 7 | Eps | Fay Reed | Date Entered Negotiation | 31/12/2026 | Could not read this date. Treated as unknown. |
| 10 | Theta | Hana Moss | Deal Stage | (blank) | Could not tell which stage this deal is in. No checks run. |
| 11 | Iota | Hana Moss | Deal Stage | Contract | This stage is not in your stage list or closed list. No checks run. |
