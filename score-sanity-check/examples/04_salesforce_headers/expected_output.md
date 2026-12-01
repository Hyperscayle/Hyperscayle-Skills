# Score Sanity Check Report

**Summary**
- Rows in file: 7
- Records checked: 6
- Records flagged: 4
- Records not checked: 1
- Rows that need a look: 1
- Checks skipped: None

**Flags by check**
| Check | Records flagged |
|---|---|
| A. High score in an early stage | 1 |
| B. Low score in a late stage | 1 |
| C. Score outside the allowed range | 1 |
| D. Qualified with no qualifying action | 1 |

**E. Same score on many records:** Skipped. Fewer than 10 records have a readable score.

## Flagged records by owner

### Dev Rao (3 of 3 checked records flagged)
| Record | Stage | Score | Failed checks |
|---|---|---|---|
| Lee Kim | Closed - Converted | 12 | B: score 12 in late stage Closed - Converted |
| Max Odell | Working - Contacted | 101 | C: score 101 is above the maximum of 100 |
| Ruiz, Ana | Open - Not Contacted | 90 | A: score 90 in early stage Open - Not Contacted |

### Eli Moss (1 of 3 checked records flagged)
| Record | Stage | Score | Failed checks |
|---|---|---|---|
| Nia Park | Closed - Converted | 70 | D: qualified with no qualifying action |

## Records not checked
| Row | Record | Owner | Why |
|---|---|---|---|
| 7 | Pia Cruz | Eli Moss | No score |

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 8 | Quinn Hale | Eli Moss | Lead Score | 85% | Could not read this score. Checks A, B and C skipped. |
