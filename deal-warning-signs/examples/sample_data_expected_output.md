# Deal Warning Signs Report

As of 2026-11-24

**Summary**
- Rows in file: 46
- Closed deals skipped: 2
- Open deals reviewed: 43
- Deals flagged: 27
- Rows that need a look: 3

**Flags by check**
| Check | Deals flagged |
|---|---|
| A. Late stage with fewer than 2 contacts | 8 |
| B. No next step | 6 |
| C. No recent meeting (late stage, over 21 days) | 12 |
| D. Close date too near for the stage (within 14 days) | 8 |
| E. Deal over 3 times the median | 2 |

Median open deal: 50,000

## Flagged deals by owner

### Dana Cole (3 of 8 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Acme Renewal | Proposal | B: no next step |
| Fern Renewal | Discovery | B: no next step |
| Flint Renewal | Discovery | D: closes in 4 days, still in Discovery |

### Eli Park (4 of 9 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Bolt Expansion | Discovery | D: closes in 11 days, still in Discovery |
| Gale Expansion | Qualified | D: closes in 4 days, still in Qualified |
| Grove Expansion | Negotiation | A: 1 contact; C: last meeting 34 days ago; E: 4.1 times the median open deal |
| Vale Expansion | Proposal | C: no meeting on record |

### Fay Reed (8 of 9 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Cedar Platform | Proposal | C: last meeting 26 days ago |
| Coral Platform | Negotiation | A: 1 contact; C: last meeting 22 days ago |
| Haze Platform | Negotiation | A: 1 contact; C: no meeting on record |
| Hill Platform | Qualified | D: closes in 8 days, still in Qualified |
| Maple Platform | Qualified | D: closes in 12 days, still in Qualified |
| Moss Platform | Qualified | B: no next step |
| Rue Platform | Negotiation | C: last meeting 32 days ago; E: 4.3 times the median open deal |
| Wren Platform | Negotiation | A: 1 contact; C: no meeting on record |

### Gus Lane (6 of 8 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Dune Upgrade | Discovery | B: no next step |
| Iris Upgrade | Negotiation | A: 1 contact; C: no meeting on record |
| Nest Upgrade | Qualified | D: closes in 10 days, still in Qualified |
| Nova Upgrade | Negotiation | A: 0 contacts |
| Sage Upgrade | Qualified | B: no next step |
| Yarn Upgrade | Proposal | A: 1 contact |

### Hana Moss (6 of 8 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Echo Rollout | Proposal | C: last meeting 25 days ago |
| Ember Rollout | Qualified | D: closes in 7 days, still in Qualified |
| Jade Rollout | Negotiation | A: 1 contact; C: last meeting 27 days ago |
| Jet Rollout | Negotiation | C: last meeting 22 days ago |
| Oak Rollout | Negotiation | B: no next step; C: last meeting 40 days ago |
| Tide Rollout | Discovery | D: closes in 14 days, still in Discovery |

All clear: (No owner) (1 open deal)

## Rows that need a look
| Row | Deal | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 45 | Summit Pilot | Eli Park | Amount | TBD | Could not read this amount. Check E skipped. |
| 46 | Tango Deal | Fay Reed | Contact Count | x | Could not read this number. Check A skipped. |
| 47 | Upland Deal | Hana Moss | Deal Stage | (blank) | Could not tell which stage this deal is in. No checks run. |
