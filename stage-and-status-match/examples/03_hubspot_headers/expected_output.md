# Stage and Status Match Report

**Summary**
- Rows in file: 9
- Records checked: 8
- Records flagged: 2
- Records not checked: 1
- Rows that need a look: 1
- Checks skipped: B and C (no closed date column set)

**Flags by check**
| Check | Records flagged |
|---|---|
| A. Status does not fit the stage | 2 |
| B. Closed status with no closed date | Skipped |
| C. Open status with a closed date | Skipped |

## Flagged records by owner

### Jo Lane (1 of 3 checked records flagged)
| Record | Stage | Status | Failed checks |
|---|---|---|---|
| ben@example.com | Customer | New | A: status New does not fit Customer |

### Kim Roy (1 of 4 checked records flagged)
| Record | Stage | Status | Failed checks |
|---|---|---|---|
| di@example.com | Subscriber | Connected | A: status Connected does not fit Subscriber |

All clear: Pat Dunn (1 checked record)

## Records not checked
| Row | Record | Owner | Why |
|---|---|---|---|
| 10 | ivy@example.com | Pat Dunn | No status |

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 8 | gus@example.com | Kim Roy | Lifecycle Stage | Partner | This stage is not in your stage list. Check A skipped. |
