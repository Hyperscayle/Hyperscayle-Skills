# Forecast Accuracy Report

As of 2026-11-24

**Summary**
- Rows in file: 15
- Open periods skipped: 1
- Rows set aside: 4
- Rows reviewed: 10
- Rows flagged: 4
- Rows that need a look: 6

**Flags by check**
| Check | Flagged |
|---|---|
| A. Actual more than 20% under forecast | 2 rows |
| B. Actual more than 20% over forecast | 0 rows |
| C. Short of forecast 3 periods in a row | 0 rows |
| D. No forecast | 2 rows |
| E. Team total more than 10% off forecast | 1 period |

## Flagged periods by owner

### amy lee (1 of 3 periods flagged)
| Period | Forecast | Actual | Gap | Failed checks |
|---|---|---|---|---|
| 2026-Q3 | £ 100,000 | £79999.99 | -20% | A: actual 20% below forecast |

### cy dunn (2 of 2 periods flagged)
| Period | Forecast | Actual | Gap | Failed checks |
|---|---|---|---|---|
| 2026-Q1 | 0 | 5 | n/a | D: forecast is 0 |
| 2026-Q2 | 20000 | 0 | -100% | A: actual 100% below forecast |

### dee fox (1 of 2 periods flagged)
| Period | Forecast | Actual | Gap | Failed checks |
|---|---|---|---|---|
| 2026-Q3 | 0 | abc | n/a | D: forecast is 0 |

All clear: ben ortiz (3 periods)

## Team by period
| Period | Forecast | Actual | Gap | Check E |
|---|---|---|---|---|
| 2026-Q1 | 150,000 | 144,000.50 | -4% | OK |
| 2026-Q2 | 160,000 | 150,000 | -6% | OK |
| 2026-Q3 | 150,000 | 119,999.99 | -20% | E: team 20% below forecast |

## Rows that need a look
| Row | Owner | Period | Field | Value | What happened |
|---|---|---|---|---|---|
| 6 | ben ortiz | 2026-Q2 | Actual Amount | -100 | Could not read this amount. Checks A, B and C skipped, and the row is left out of the team total. |
| 8 | cy dunn | 2026-09-30 | Period | 2026-09-30 | Could not read this period. Row set aside. |
| 9 | cy dunn | 2026-09 | Period | 2026-09 | Could not read this period. Row set aside. |
| 13 | dee fox | 2026-Q4 | Period | Q4 2026 | This owner and period appear on more than one row. Rows set aside. |
| 14 | dee fox | 2026-Q4 | Period | 2026-Q4 | This owner and period appear on more than one row. Rows set aside. |
| 15 | dee fox | 2026-Q3 | Actual Amount | abc | Could not read this amount. Checks A, B and C skipped, and the row is left out of the team total. |
