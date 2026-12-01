# Deal Warning Signs Report

As of 2026-11-24

**Summary**
- Rows in file: 10
- Closed deals skipped: 1
- Open deals reviewed: 9
- Deals flagged: 6
- Rows that need a look: 4

**Flags by check**
| Check | Deals flagged |
|---|---|
| A. Late stage with fewer than 2 contacts | 2 |
| B. No next step | 1 |
| C. No recent meeting (late stage, over 21 days) | 1 |
| D. Close date too near for the stage (within 14 days) | 2 |
| E. Deal over 3 times the median | 1 |

Median open deal: 39,000

## Flagged deals by owner

### Dana Cole (2 of 3 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Alpha | Proposal | A: 0 contacts |
| Beta | negotiation | B: no next step; C: last meeting 22 days ago |

### Eli Park (1 of 2 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Zeta | Qualified | D: closes in 0 days, still in Qualified |

### Fay Reed (2 of 3 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| (No name, row 10) | Proposal | E: 7.7 times the median open deal |
| Eta | Proposal | A: 1 contact |

### Hana Moss (1 of 1 open deal flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Iota | Discovery | D: closes in 14 days, still in Discovery |

## Rows that need a look
| Row | Deal | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 4 | Gamma | Dana Cole | Last Meeting Date | Q4 | Could not read this date. Check C skipped. |
| 8 | Eta | Fay Reed | Close Date | TBD | Could not read this date. Check D skipped. |
| 9 | Theta | Fay Reed | Amount | -100 | Could not read this amount. Check E skipped. |
| 11 | Iota | Hana Moss | Contact Count | 3.5 | Could not read this number. Check A skipped. |
