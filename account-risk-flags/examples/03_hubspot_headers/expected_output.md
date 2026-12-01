# Account Risk Report

As of 2026-11-24

**Summary**
- Rows in file: 16
- Inactive accounts skipped: 1
- Active accounts reviewed: 15
- Accounts flagged: 8
- Rows that need a look: 3

**Flags by check**
| Check | Accounts flagged |
|---|---|
| A. Renewing within 90 days with no recent contact (over 30 days) | 3 |
| B. Renewal date passed | 1 |
| C. Usage down more than 30% | 1 |
| D. More than 3 open tickets | 1 |
| E. Fewer than 2 contacts | 2 |

## Flagged accounts by owner

### Dana Cole (3 of 4 active accounts flagged)
| Account | Status | Failed checks |
|---|---|---|
| Birch Ltd | Active | A: renews in 26 days, last contact 45 days ago |
| Cedar Inc | Active | B: renewal date passed 14 days ago |
| Knoll Co | Active | A: renews in 90 days, last contact 84 days ago |

### Eli Park (2 of 5 active accounts flagged)
| Account | Status | Failed checks |
|---|---|---|
| Delta LLC | Active | D: 4 open tickets |
| Ember Co | Active | C: usage down 40% |

### Fay Reed (3 of 4 active accounts flagged)
| Account | Status | Failed checks |
|---|---|---|
| Gale Corp | Active | E: 1 contact |
| Iris Inc | Active | E: 0 contacts |
| Jade Ltd | Active | A: renews in 29 days, no contact on record |

All clear: Hana Moss (1 active account), (No owner) (1 active account)

## Rows that need a look
| Row | Account | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 15 | Nest Co | Eli Park | Renewal Date | TBD | Could not read this date. Checks A and B skipped. |
| 15 | Nest Co | Eli Park | Number of Associated Contacts | x | Could not read this number. Check E skipped. |
| 16 | Oak Co | Fay Reed | Usage Last 30 Days | abc | Could not read this number. Check C skipped. |
