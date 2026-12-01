# Account Risk Report

As of 2026-11-24

**Summary**
- Rows in file: 46
- Inactive accounts skipped: 2
- Active accounts reviewed: 44
- Accounts flagged: 22
- Rows that need a look: 2

**Flags by check**
| Check | Accounts flagged |
|---|---|
| A. Renewing within 90 days with no recent contact (over 30 days) | 2 |
| B. Renewal date passed | 1 |
| C. Usage down more than 30% | 5 |
| D. More than 3 open tickets | 9 |
| E. Fewer than 2 contacts | 10 |

## Flagged accounts by owner

### Dana Cole (4 of 8 active accounts flagged)
| Account | Status | Failed checks |
|---|---|---|
| Acme Co | Active | C: usage down 69% |
| Amber Co | Active | D: 6 open tickets; E: 1 contact |
| Flint Co | Active | D: 8 open tickets |
| Pine Co | Active | D: 7 open tickets |

### Eli Park (5 of 9 active accounts flagged)
| Account | Status | Failed checks |
|---|---|---|
| Birch Group | Active | C: usage down 43% |
| Gale Group | Active | D: 4 open tickets |
| Grove Group | At Risk | D: 4 open tickets |
| Lime Group | Active | E: 1 contact |
| Quill Group | Active | C: usage down 58%; D: 8 open tickets |

### Fay Reed (3 of 10 active accounts flagged)
| Account | Status | Failed checks |
|---|---|---|
| Coral Ltd | Active | E: 1 contact |
| Hill Ltd | Active | A: renews in 12 days, last contact 33 days ago |
| Vortex Ltd | Active | A: renews in 26 days, last contact 65 days ago |

### Gus Lane (3 of 8 active accounts flagged)
| Account | Status | Failed checks |
|---|---|---|
| Iris Partners | At Risk | E: 1 contact |
| Willow Co | Active | B: renewal date passed 23 days ago |
| Yarn Partners | Active | D: 5 open tickets |

### Hana Moss (7 of 8 active accounts flagged)
| Account | Status | Failed checks |
|---|---|---|
| Echo Systems | Active | E: 0 contacts |
| Ember Systems | Active | D: 5 open tickets; E: 1 contact |
| Jade Systems | Active | C: usage down 60% |
| Jet Systems | Active | D: 6 open tickets; E: 1 contact |
| Oak Systems | Active | E: 1 contact |
| Tide Systems | Active | C: usage down 67%; E: 0 contacts |
| Zinc Systems | Active | E: 0 contacts |

All clear: (No owner) (1 active account)

## Rows that need a look
| Row | Account | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 43 | Summit Co | Eli Park | Renewal Date | TBD | Could not read this date. Checks A and B skipped. |
| 44 | Tango Ltd | Fay Reed | Open Tickets | x | Could not read this number. Check D skipped. |
