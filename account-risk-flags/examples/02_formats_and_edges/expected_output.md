# Account Risk Report

As of 2026-11-24

**Summary**
- Rows in file: 9
- Inactive accounts skipped: 1
- Active accounts reviewed: 8
- Accounts flagged: 4
- Rows that need a look: 5

**Flags by check**
| Check | Accounts flagged |
|---|---|
| A. Renewing within 90 days with no recent contact (over 30 days) | 1 |
| B. Renewal date passed | 0 |
| C. Usage down more than 30% | 2 |
| D. More than 3 open tickets | 1 |
| E. Fewer than 2 contacts | 1 |

## Flagged accounts by owner

### Dana Cole (3 of 3 active accounts flagged)
| Account | Status | Failed checks |
|---|---|---|
| Alpha | Active | C: usage down 40% |
| Beta | active | A: renews in 37 days, last contact 70 days ago |
| Gamma | Active | C: usage down 50% |

### Fay Reed (1 of 2 active accounts flagged)
| Account | Status | Failed checks |
|---|---|---|
| (No name, row 9) | Active | D: 10 open tickets; E: 0 contacts |

All clear: Eli Park (2 active accounts), Hana Moss (1 active account)

## Rows that need a look
| Row | Account | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 6 | Eps | Eli Park | Last Contact Date | Q3 | Could not read this date. Check A skipped. |
| 7 | Zeta | Eli Park | Renewal Date | 31/12/2026 | Could not read this date. Checks A and B skipped. |
| 8 | Eta | Fay Reed | Contact Count | 2.5 | Could not read this number. Check E skipped. |
| 8 | Eta | Fay Reed | Open Tickets | three | Could not read this number. Check D skipped. |
| 10 | Theta | Hana Moss | Usage Last 30 Days | -5 | Could not read this number. Check C skipped. |
