# Score Sanity Check Report

**Summary**
- Rows in file: 30
- Records checked: 28
- Records flagged: 9
- Records not checked: 2
- Rows that need a look: 2
- Checks skipped: None

**Flags by check**
| Check | Records flagged |
|---|---|
| A. High score in an early stage | 3 |
| B. Low score in a late stage | 3 |
| C. Score outside the allowed range | 2 |
| D. Qualified with no qualifying action | 2 |

**E. Same score on many records:** Flagged. Score 50 is on 12 of 27 scored records (44%).

## Flagged records by owner

### Ana Silva (3 of 6 checked records flagged)
| Record | Stage | Score | Failed checks |
|---|---|---|---|
| Birch Labs | Prospecting | 92 | A: score 92 in early stage Prospecting |
| Dove Media | Negotiation | 18 | B: score 18 in late stage Negotiation |
| Flint Works | Lead | 64 | D: qualified with no qualifying action |

### Ben Cho (3 of 6 checked records flagged)
| Record | Stage | Score | Failed checks |
|---|---|---|---|
| Ivory Home | Lead | 85 | A: score 85 in early stage Lead |
| Kite Studio | Qualified | 120 | C: score 120 is above the maximum of 100 |
| Lumen Co | Closed Won | 7 | B: score 7 in late stage Closed Won |

### Cara Diaz (1 of 5 checked records flagged)
| Record | Stage | Score | Failed checks |
|---|---|---|---|
| Pine Ridge | Prospecting | 80 | A: score 80 in early stage Prospecting; D: qualified with no qualifying action |

### Dev Rao (2 of 6 checked records flagged)
| Record | Stage | Score | Failed checks |
|---|---|---|---|
| Vale Systems | Qualified | -10 | C: score -10 is below the minimum of 0 |
| Wren Labs | Closed Won | 20 | B: score 20 in late stage Closed Won |

All clear: Eli Moss (5 checked records)

## Records not checked
| Row | Record | Owner | Why |
|---|---|---|---|
| 8 | Grove Foods | Ana Silva | No score |
| 20 | Slate Bio | Cara Diaz | No score |

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 14 | Maple Group | Ben Cho | Score | High | Could not read this score. Checks A, B and C skipped. |
| 19 | Reed Supply | Cara Diaz | Qualified Date | TBD | Could not read this date. Check D skipped. |
