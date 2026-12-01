# Forecast Accuracy Report

As of 2026-11-24

**Summary**
- Rows in file: 20
- Open periods skipped: 1
- Rows set aside: 3
- Rows reviewed: 16
- Rows flagged: 10
- Rows that need a look: 5

**Flags by check**
| Check | Flagged |
|---|---|
| A. Actual more than 20% under forecast | 7 rows |
| B. Actual more than 20% over forecast | 1 row |
| C. Short of forecast 3 periods in a row | 1 row |
| D. No forecast | 2 rows |
| E. Team total more than 10% off forecast | 3 periods |

## Flagged periods by owner

### Dana Cole (2 of 3 periods flagged)
| Period | Forecast | Actual | Gap | Failed checks |
|---|---|---|---|---|
| 2026-Q1 | 100000 | 60000 | -40% | A: actual 40% below forecast |
| 2026-Q2 | 100000 | 79000 | -21% | A: actual 21% below forecast |

### Eli Park (3 of 3 periods flagged)
| Period | Forecast | Actual | Gap | Failed checks |
|---|---|---|---|---|
| 2026-Q1 | 90000 | 50000 | -44% | A: actual 44% below forecast |
| 2026-Q2 | 90000 | 60000 | -33% | A: actual 33% below forecast |
| 2026-Q3 | 90000 | 65000 | -28% | A: actual 28% below forecast; C: short of forecast 3 periods in a row (2026-Q1 to 2026-Q3) |

### Fay Ruiz (1 of 2 periods flagged)
| Period | Forecast | Actual | Gap | Failed checks |
|---|---|---|---|---|
| 2026-Q3 | 100000 | 121000 | +21% | B: actual 21% above forecast |

### Gus Lund (2 of 2 periods flagged)
| Period | Forecast | Actual | Gap | Failed checks |
|---|---|---|---|---|
| 2026-Q1 | 80000 | 40000 | -50% | A: actual 50% below forecast |
| 2026-Q3 | 80000 | 50000 | -38% | A: actual 38% below forecast |

### Hana Webb (2 of 3 periods flagged)
| Period | Forecast | Actual | Gap | Failed checks |
|---|---|---|---|---|
| 2026-Q1 |  | 45000 | n/a | D: no forecast entered |
| 2026-Q2 | 0 | 30000 | n/a | D: forecast is 0 |

All clear: Ivy Moss (2 periods), (No owner) (1 period)

## Team by period
| Period | Forecast | Actual | Gap | Check E |
|---|---|---|---|---|
| 2026-Q1 | 270,000 | 150,000 | -44% | E: team 44% below forecast |
| 2026-Q2 | 290,000 | 259,000 | -11% | E: team 11% below forecast |
| 2026-Q3 | 420,000 | 366,000 | -13% | E: team 13% below forecast |

## Rows that need a look
| Row | Owner | Period | Field | Value | What happened |
|---|---|---|---|---|---|
| 17 | Ivy Moss | 2026-Q1 | Forecast Amount | TBD | Could not read this amount. Checks A, B and C skipped, and the row is left out of the team total. |
| 18 | Ivy Moss | 2026-Q2 | Actual Amount | abc | Could not read this amount. Checks A, B and C skipped, and the row is left out of the team total. |
| 19 | Ivy Moss | Quarter three | Period | Quarter three | Could not read this period. Row set aside. |
| 20 | Jay Kerr | 2026-Q1 | Period | 2026-Q1 | This owner and period appear on more than one row. Rows set aside. |
| 21 | Jay Kerr | 2026-Q1 | Period | Q1 2026 | This owner and period appear on more than one row. Rows set aside. |
