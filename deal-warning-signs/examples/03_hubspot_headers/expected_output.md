# Deal Warning Signs Report

As of 2026-11-24

**Summary**
- Rows in file: 18
- Closed deals skipped: 1
- Open deals reviewed: 15
- Deals flagged: 8
- Rows that need a look: 4

**Flags by check**
| Check | Deals flagged |
|---|---|
| A. Late stage with fewer than 2 contacts | 1 |
| B. No next step | 2 |
| C. No recent meeting (late stage, over 21 days) | 2 |
| D. Close date too near for the stage (within 14 days) | 2 |
| E. Deal over 3 times the median | 1 |

Median open deal: 39,000

## Flagged deals by owner

### Dana Cole (3 of 4 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Birch Expansion | Contract Sent | A: 1 contact |
| Cedar Platform | Presentation Scheduled | B: no next step |
| Knoll Add-on | Qualified To Buy | D: closes in 14 days, still in Qualified To Buy |

### Eli Park (3 of 5 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Delta Upgrade | Contract Sent | C: last meeting 30 days ago |
| Ember Rollout | Presentation Scheduled | C: no meeting on record |
| Fern Pilot | Appointment Scheduled | D: closes in 9 days, still in Appointment Scheduled |

### Fay Reed (2 of 4 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Gale Bundle | Qualified To Buy | B: no next step |
| Hill Annual | Presentation Scheduled | E: 6.4 times the median open deal |

All clear: Hana Moss (1 open deal), (No owner) (1 open deal)

## Rows that need a look
| Row | Deal | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 15 | Nest Deal | Eli Park | Number of Associated Contacts | x | Could not read this number. Check A skipped. |
| 16 | Oak Deal | Fay Reed | Amount | TBD | Could not read this amount. Check E skipped. |
| 17 | Pine Deal | Dana Cole | Deal Stage | (blank) | Could not tell which stage this deal is in. No checks run. |
| 18 | Quill Deal | Fay Reed | Deal Stage | Intake | This stage is not in your stage list or closed list. No checks run. |
