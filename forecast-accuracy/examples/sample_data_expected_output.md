# Forecast Accuracy Report

As of 2026-11-24

**Summary**
- Rows in file: 41
- Open periods skipped: 3
- Rows set aside: 1
- Rows reviewed: 37
- Rows flagged: 10
- Rows that need a look: 2

**Flags by check**
| Check | Flagged |
|---|---|
| A. Actual more than 20% under forecast | 6 rows |
| B. Actual more than 20% over forecast | 2 rows |
| C. Short of forecast 3 periods in a row | 1 row |
| D. No forecast | 2 rows |
| E. Team total more than 10% off forecast | 1 period |

## Flagged periods by owner

### Dana Cole (1 of 7 periods flagged)
| Period | Forecast | Actual | Gap | Failed checks |
|---|---|---|---|---|
| 2026-Q1 | 110000 | 85000 | -23% | A: actual 23% below forecast |

### Eli Park (3 of 7 periods flagged)
| Period | Forecast | Actual | Gap | Failed checks |
|---|---|---|---|---|
| 2026-Q1 | 95000 | 70000 | -26% | A: actual 26% below forecast |
| 2026-Q2 | 100000 | 72000 | -28% | A: actual 28% below forecast |
| 2026-Q3 | 100000 | 65000 | -35% | A: actual 35% below forecast; C: short of forecast 3 periods in a row (2026-Q1 to 2026-Q3) |

### Fay Ruiz (2 of 7 periods flagged)
| Period | Forecast | Actual | Gap | Failed checks |
|---|---|---|---|---|
| 2025-Q2 | 80000 | 101000 | +26% | B: actual 26% above forecast |
| 2026-Q1 | 90000 | 115000 | +28% | B: actual 28% above forecast |

### Gus Lund (3 of 7 periods flagged)
| Period | Forecast | Actual | Gap | Failed checks |
|---|---|---|---|---|
| 2025-Q2 | 70000 | 50000 | -29% | A: actual 29% below forecast |
| 2026-Q2 |  | 80000 | n/a | D: no forecast entered |
| 2026-Q3 | 80000 | 62000 | -23% | A: actual 23% below forecast |

### Hana Webb (1 of 7 periods flagged)
| Period | Forecast | Actual | Gap | Failed checks |
|---|---|---|---|---|
| 2025-Q4 | 0 | 62000 | n/a | D: forecast is 0 |

All clear: Iris Nolan (1 period), (No owner) (1 period)

## Team by period
| Period | Forecast | Actual | Gap | Check E |
|---|---|---|---|---|
| 2025-Q1 | 400,000 | 395,000 | -1% | OK |
| 2025-Q2 | 400,000 | 404,000 | +1% | OK |
| 2025-Q3 | 425,000 | 430,000 | +1% | OK |
| 2025-Q4 | 365,000 | 360,000 | -1% | OK |
| 2026-Q1 | 440,000 | 413,000 | -6% | OK |
| 2026-Q2 | 415,000 | 384,000 | -7% | OK |
| 2026-Q3 | 395,000 | 341,000 | -14% | E: team 14% below forecast |

## Rows that need a look
| Row | Owner | Period | Field | Value | What happened |
|---|---|---|---|---|---|
| 41 | Iris Nolan | Quarter three | Period | Quarter three | Could not read this period. Row set aside. |
| 42 | Iris Nolan | 2026-Q2 | Forecast Amount | TBD | Could not read this amount. Checks A, B and C skipped, and the row is left out of the team total. |
