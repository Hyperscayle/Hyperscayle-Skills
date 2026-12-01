# Deal Velocity Report

As of 2026-11-24

**Summary**
- Rows in file: 48
- Closed deals skipped: 3
- Open deals reviewed: 44
- Deals flagged: 21
- Rows that need a look: 2

**Flags by check**
| Check | Deals flagged |
|---|---|
| A. Stuck in current stage | 13 |
| B. Open more than 90 days | 1 |
| C. Slow earlier stage | 12 |
| D. Dates out of order | 1 |
| E. Missing entry date for current stage | 1 |

**Days in each completed stage**
Completed stages of open deals, measured from the entry date of the stage to the entry date of the next stage.

| Stage | Deals measured | Average days | Longest | Limit |
|---|---|---|---|---|
| Qualified | 26 | 14 | 26 | 14 |
| Discovery | 10 | 15 | 26 | 21 |
| Proposal | 5 | 16 | 28 | 21 |

## Flagged deals by owner

### Dana Cole (3 of 8 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Flint Renewal | Qualified | A: 20 days in Qualified |
| Kite Renewal | Negotiation | A: 19 days in Negotiation; C: Qualified took 15 days |
| Umber Renewal | Discovery | C: Qualified took 18 days |

### Eli Park (4 of 9 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Birch Expansion | Qualified | A: 18 days in Qualified |
| Lime Expansion | Discovery | C: Qualified took 17 days |
| Quill Expansion | Qualified | A: 16 days in Qualified |
| Upland Deal | Discovery | E: no entry date for Discovery |

### Fay Reed (3 of 9 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Coral Platform | Qualified | A: 15 days in Qualified |
| Rue Platform | Qualified | A: 22 days in Qualified |
| Tango Deal | Proposal | D: Discovery dated before Qualified |

### Gus Lane (8 of 9 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Delta Upgrade | Discovery | C: Qualified took 24 days |
| Dune Upgrade | Discovery | A: 33 days in Discovery; C: Qualified took 18 days |
| Iris Upgrade | Discovery | A: 30 days in Discovery; C: Qualified took 24 days |
| Ivy Upgrade | Negotiation | A: 31 days in Negotiation; B: open 99 days; C: Qualified took 18 days, Discovery took 26 days, Proposal took 24 days |
| Nest Upgrade | Discovery | C: Qualified took 17 days |
| Nova Upgrade | Discovery | C: Qualified took 26 days |
| Sage Upgrade | Negotiation | C: Qualified took 22 days, Discovery took 24 days, Proposal took 28 days |
| Yarn Upgrade | Discovery | A: 33 days in Discovery; C: Qualified took 26 days |

### Hana Moss (3 of 8 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Ember Rollout | Qualified | A: 19 days in Qualified |
| Tide Rollout | Qualified | A: 21 days in Qualified |
| Zinc Rollout | Proposal | A: 23 days in Proposal; C: Qualified took 18 days |

All clear: (No owner) (1 open deal)

## Rows that need a look
| Row | Deal | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 48 | Vortex Deal | Gus Lane | Date Entered Qualified | TBD | Could not read this date. Treated as unknown. |
| 49 | Willow Deal | Hana Moss | Deal Stage | (blank) | Could not tell which stage this deal is in. No checks run. |
