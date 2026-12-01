# Stage and Status Match Report

**Summary**
- Rows in file: 8
- Records checked: 7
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
| ben@example.com | Customer | Working | A: status Working does not fit Customer |

### Kim Roy (1 of 3 checked records flagged)
| Record | Stage | Status | Failed checks |
|---|---|---|---|
| di@example.com | Marketing Qualified | Accepted | A: status Accepted does not fit Marketing Qualified |

All clear: Pat Dunn (1 checked record)

## Records not checked
| Row | Record | Owner | Why |
|---|---|---|---|
| 9 | hal@example.com | Pat Dunn | No stage |

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 8 | gus@example.com | Pat Dunn | Lifecycle Stage | Churned | This stage is not in your stage list. Check A skipped. |
