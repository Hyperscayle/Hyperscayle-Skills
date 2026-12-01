# Stage and Status Match Report

**Summary**
- Rows in file: 15
- Records checked: 12
- Records flagged: 3
- Records not checked: 3
- Rows that need a look: 4
- Checks skipped: None

**Flags by check**
| Check | Records flagged |
|---|---|
| A. Status does not fit the stage | 1 |
| B. Closed status with no closed date | 0 |
| C. Open status with a closed date | 2 |

## Flagged records by owner

### Uma Reyes (1 of 4 checked records flagged)
| Record | Stage | Status | Failed checks |
|---|---|---|---|
| Zinnia Co | Proposal | Won | A: status Won does not fit Proposal |

### Vic Hale (2 of 3 checked records flagged)
| Record | Stage | Status | Failed checks |
|---|---|---|---|
| Birch Two | Prospecting | Open | C: status Open has a closed date |
| Cypress Co | Qualified | Open | C: status Open has a closed date |

All clear: Sam Vale (3 checked records), Tia Brooks (1 checked record), (No owner) (1 checked record)

## Records not checked
| Row | Record | Owner | Why |
|---|---|---|---|
| 6 | Pine Labs | Tia Brooks | No stage |
| 7 | Quill Co | Tia Brooks | No status |
| 8 | Reed Inc | Tia Brooks | No stage and no status |

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 9 | Sage Ltd | Tia Brooks | Stage | Closed-Won | This stage is not in your stage list. Check A skipped. |
| 10 | Thyme Co | Uma Reyes | Closed Date | TBD | Could not read this date. Checks B and C skipped. |
| 11 | Willow Co | Uma Reyes | Closed Date | 31/12/2026 | Could not read this date. Checks B and C skipped. |
| 13 | Zinnia Co | Uma Reyes | Closed Date | 46300 | Could not read this date. Checks B and C skipped. |
