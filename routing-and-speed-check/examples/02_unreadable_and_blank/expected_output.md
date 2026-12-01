# Routing and Speed Report

As of 2026-11-24

**Summary**
- Rows in file: 11
- Closed records skipped: 1
- Open records reviewed: 10
- Records flagged: 2
- Rows that need a look: 6

**Flags by check**
| Check | Records flagged |
|---|---|
| A. No owner (more than 1 day old) | 0 |
| B. Slow to assign (more than 1 day) | 1 |
| C. No first touch (more than 2 days old) | 1 |
| D. Slow first touch (more than 2 days) | 1 |
| E. Bounced between owners (more than 2 changes) | 1 |

## Flagged records by owner

### Eli Park (1 of 3 open records flagged)
| Record | Status | Failed checks |
|---|---|---|
| Uma Rao | New | B: assigned after 2 days; D: first touch after 6 days |

### Fay Reed (1 of 3 open records flagged)
| Record | Status | Failed checks |
|---|---|---|
| (No name, row 6) | New | C: no first touch after 12 days; E: owner changed 5 times |

All clear: Dana Cole (4 open records)

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 2 | Nia Park | Dana Cole | Create Date | (blank) | Create date is blank. Checks A to D skipped. |
| 3 | Omar Diaz | Dana Cole | Create Date | TBD | Could not read this date. Checks A to D skipped. |
| 4 | Pia Lund | Eli Park | Assigned Date | 46300 | Could not read this date. Check B skipped. |
| 5 | Quin Shah | Eli Park | First Touch Date | Q1 2027 | Could not read this date. Check D skipped. |
| 5 | Quin Shah | Eli Park | Owner Change Count | x | Could not read this number. Check E skipped. |
| 9 | Tess Vega | Dana Cole | Create Date | 31/12/2026 | Could not read this date. Checks A to D skipped. |
