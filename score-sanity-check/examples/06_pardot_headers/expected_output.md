# Score Sanity Check Report

**Summary**
- Rows in file: 7
- Records checked: 6
- Records flagged: 4
- Records not checked: 1
- Rows that need a look: 0
- Checks skipped: D (no qualified date or qualifying action column set)

**Flags by check**
| Check | Records flagged |
|---|---|
| A. High score in an early stage | 1 |
| B. Low score in a late stage | 2 |
| C. Score outside the allowed range | 1 |
| D. Qualified with no qualifying action | Skipped |

**E. Same score on many records:** Skipped. Fewer than 10 records have a readable score.

## Flagged records by owner

### Dev Rao (3 of 3 checked records flagged)
| Record | Stage | Score | Failed checks |
|---|---|---|---|
| a@y.example | Lead | 120 | A: score 120 in early stage Lead |
| b@y.example | Opportunity | 10 | B: score 10 in late stage Opportunity |
| c@y.example | Lead | -5 | C: score -5 is below the minimum of 0 |

### Eli Moss (1 of 3 checked records flagged)
| Record | Stage | Score | Failed checks |
|---|---|---|---|
| f@y.example | Customer | 0 | B: score 0 in late stage Customer |

## Records not checked
| Row | Record | Owner | Why |
|---|---|---|---|
| 8 | g@y.example | Eli Moss | No score |

## Rows that need a look
None.
