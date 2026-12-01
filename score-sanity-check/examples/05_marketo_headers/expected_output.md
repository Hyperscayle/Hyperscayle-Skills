# Score Sanity Check Report

**Summary**
- Rows in file: 7
- Records checked: 6
- Records flagged: 3
- Records not checked: 1
- Rows that need a look: 2
- Checks skipped: C (no minimum or maximum set)

**Flags by check**
| Check | Records flagged |
|---|---|
| A. High score in an early stage | 1 |
| B. Low score in a late stage | 1 |
| C. Score outside the allowed range | Skipped |
| D. Qualified with no qualifying action | 1 |

**E. Same score on many records:** Skipped. Fewer than 10 records have a readable score.

## Flagged records by owner

### Ana Silva (2 of 2 checked records flagged)
| Record | Stage | Score | Failed checks |
|---|---|---|---|
| a@x.example | Lead | 150 | A: score 150 in early stage Lead |
| b@x.example | Customer | -20 | B: score -20 in late stage Customer |

### Ben Cho (1 of 2 checked records flagged)
| Record | Stage | Score | Failed checks |
|---|---|---|---|
| c@x.example | Marketing Qualified | 60 | D: qualified with no qualifying action |

All clear: Cara Diaz (2 checked records)

## Records not checked
| Row | Record | Owner | Why |
|---|---|---|---|
| 6 | e@x.example | Ben Cho | No score |

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 8 | g@x.example | Cara Diaz | Lead Score | N/A | Could not read this score. Checks A, B and C skipped. |
| 8 | g@x.example | Cara Diaz | MQL Date | TBD | Could not read this date. Check D skipped. |
