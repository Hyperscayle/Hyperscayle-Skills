# Score Sanity Check Report

**Summary**
- Rows in file: 10
- Records checked: 9
- Records flagged: 5
- Records not checked: 1
- Rows that need a look: 0
- Checks skipped: None

**Flags by check**
| Check | Records flagged |
|---|---|
| A. High score in an early stage | 1 |
| B. Low score in a late stage | 2 |
| C. Score outside the allowed range | 1 |
| D. Qualified with no qualifying action | 1 |

**E. Same score on many records:** Skipped. Fewer than 10 records have a readable score.

## Flagged records by owner

### Ana Silva (1 of 3 checked records flagged)
| Record | Stage | Score | Failed checks |
|---|---|---|---|
| ana@northwind.example | Lead | 95 | A: score 95 in early stage Lead |

### Ben Cho (3 of 3 checked records flagged)
| Record | Stage | Score | Failed checks |
|---|---|---|---|
| cy@contoso.example | Customer | 15 | B: score 15 in late stage Customer |
| dee@tailspin.example | Subscriber | -4 | C: score -4 is below the minimum of 0 |
| eve@adatum.example | Opportunity | 300 | D: qualified with no qualifying action |

### Cara Diaz (1 of 3 checked records flagged)
| Record | Stage | Score | Failed checks |
|---|---|---|---|
| ida@lucerne.example | Evangelist | 18 | B: score 18 in late stage Evangelist |

## Records not checked
| Row | Record | Owner | Why |
|---|---|---|---|
| 9 | hal@wingtip.example | Cara Diaz | No score |

## Rows that need a look
None.
