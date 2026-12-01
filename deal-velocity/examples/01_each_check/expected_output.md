# Deal Velocity Report

As of 2026-11-24

**Summary**
- Rows in file: 16
- Closed deals skipped: 2
- Open deals reviewed: 12
- Deals flagged: 5
- Rows that need a look: 3

**Flags by check**
| Check | Deals flagged |
|---|---|
| A. Stuck in current stage | 3 |
| B. Open more than 90 days | 1 |
| C. Slow earlier stage | 1 |
| D. Dates out of order | 1 |
| E. Missing entry date for current stage | 1 |

**Days in each completed stage**
Completed stages of open deals, measured from the entry date of the stage to the entry date of the next stage.

| Stage | Deals measured | Average days | Longest | Limit |
|---|---|---|---|---|
| Qualified | 6 | 12 | 19 | 14 |
| Discovery | 4 | 17 | 21 | 21 |
| Proposal | 2 | 15 | 21 | 21 |

## Flagged deals by owner

### Eli Park (3 of 3 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Delta Upgrade | Proposal | A: 35 days in Proposal |
| Ember Rollout | Negotiation | A: 54 days in Negotiation; B: open 115 days; C: Qualified took 19 days |
| Fern Pilot | Discovery | E: no entry date for Discovery |

### Fay Reed (2 of 2 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Gale Bundle | Proposal | D: Discovery dated before Qualified |
| Hill Annual | Qualified | A: 54 days in Qualified |

All clear: Dana Cole (5 open deals), Hana Moss (1 open deal), (No owner) (1 open deal)

## Rows that need a look
| Row | Deal | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 14 | Nest Deal | Eli Park | Deal Stage | (blank) | Could not tell which stage this deal is in. No checks run. |
| 15 | Oak Deal | Fay Reed | Deal Stage | Intake | This stage is not in your stage list or closed list. No checks run. |
| 16 | Pine Deal | Dana Cole | Date Entered Qualified | TBD | Could not read this date. Treated as unknown. |
