# Score Sanity Check Report

**Summary**
- Rows in file: 15
- Records checked: 13
- Records flagged: 8
- Records not checked: 2
- Rows that need a look: 8
- Checks skipped: None

**Flags by check**
| Check | Records flagged |
|---|---|
| A. High score in an early stage | 3 |
| B. Low score in a late stage | 2 |
| C. Score outside the allowed range | 1 |
| D. Qualified with no qualifying action | 2 |

**E. Same score on many records:** Skipped. Fewer than 10 records have a readable score.

## Flagged records by owner

### Kim Roy (2 of 4 checked records flagged)
| Record | Stage | Score | Failed checks |
|---|---|---|---|
| (No name, row 10) | Negotiation | 12 | B: score 12 in late stage Negotiation |
| Cove Co | Prospecting | 85% | D: qualified with no qualifying action |

### Lee Park (3 of 4 checked records flagged)
| Record | Stage | Score | Failed checks |
|---|---|---|---|
| Ember Co | prospecting | 85.5 | A: score 85.5 in early stage prospecting |
| Fern Co | Closed Won | 0 | B: score 0 in late stage Closed Won |
| Glen Co | (blank) | 50 | D: qualified with no qualifying action |

### Sam Ortiz (2 of 4 checked records flagged)
| Record | Stage | Score | Failed checks |
|---|---|---|---|
| Kelp Co | Lead | 95 | A: score 95 in early stage Lead |
| Nest Co | Qualified | -3 | C: score -3 is below the minimum of 0 |

### (No owner) (1 of 1 checked record flagged)
| Record | Stage | Score | Failed checks |
|---|---|---|---|
| Hazel Co | Lead | 90 | A: score 90 in early stage Lead |

## Records not checked
| Row | Record | Owner | Why |
|---|---|---|---|
| 2 | Acme Corp | Kim Roy | No score |
| 15 | Moss Co | Sam Ortiz | No score |

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 3 | Birch Co | Kim Roy | Score | High | Could not read this score. Checks A, B and C skipped. |
| 4 | Cove Co | Kim Roy | Score | 85% | Could not read this score. Checks A, B and C skipped. |
| 5 | Dune Co | Lee Park | Score | 1,200 | Could not read this score. Checks A, B and C skipped. |
| 7 | Fern Co | Lee Park | Qualified Date | TBD | Could not read this date. Check D skipped. |
| 9 | Hazel Co | (No owner) | Qualified Date | 31/12/2026 | Could not read this date. Check D skipped. |
| 10 | (No name, row 10) | Kim Roy | Qualified Date | 46300 | Could not read this date. Check D skipped. |
| 12 | Jade Co | Sam Ortiz | Score | N/A | Could not read this score. Checks A, B and C skipped. |
| 14 | Lark Co | Sam Ortiz | Qualified Date | Q1 2027 | Could not read this date. Check D skipped. |
