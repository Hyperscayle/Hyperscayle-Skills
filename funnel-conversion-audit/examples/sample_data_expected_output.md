# Funnel Conversion Report

As of 2026-11-24

Only records that entered a stage 30 or more days ago count toward that stage's conversion.

**Summary**
- Rows in file: 75
- Records in the funnel: 73
- Transitions flagged: 0
- Owners flagged: 5
- Rows that need a look: 2

**Flags by check**
| Check | Flags raised |
|---|---|
| A. Team conversion below the floor | 0 |
| B. Owner conversion below the floor | 4 |
| C. Owner more than 20 points below the team | 2 |
| D. Too few records to judge | 5 |
| E. More than 10% of records skipped the stage | 0 |

## Conversion by stage
| Transition | Records old enough | Converted | Conversion | Floor | Flags |
|---|---|---|---|---|---|
| Lead to Marketing Qualified | 66 | 37 | 56% | 20% | Pass |
| Marketing Qualified to Sales Qualified | 31 | 14 | 45% | 40% | Pass |
| Sales Qualified to Opportunity | 16 | 8 | 50% | 50% | Pass |

## Flagged owners

### Dana Cole (2 of 3 transitions flagged)
| Transition | Records old enough | Converted | Conversion | Failed checks |
|---|---|---|---|---|
| Marketing Qualified to Sales Qualified | 7 | 2 | 29% | B: below the 40% floor |
| Sales Qualified to Opportunity | 3 | 1 | 33% | D: only 3 records, too few to judge |

### Eli Park (1 of 3 transitions flagged)
| Transition | Records old enough | Converted | Conversion | Failed checks |
|---|---|---|---|---|
| Sales Qualified to Opportunity | 6 | 2 | 33% | B: below the 50% floor |

### Fay Reed (2 of 3 transitions flagged)
| Transition | Records old enough | Converted | Conversion | Failed checks |
|---|---|---|---|---|
| Marketing Qualified to Sales Qualified | 9 | 2 | 22% | B: below the 40% floor; C: 23 points below the team rate of 45% |
| Sales Qualified to Opportunity | 2 | 2 | 100% | D: only 2 records, too few to judge |

### Gus Lane (2 of 2 transitions flagged)
| Transition | Records old enough | Converted | Conversion | Failed checks |
|---|---|---|---|---|
| Lead to Marketing Qualified | 12 | 2 | 17% | B: below the 20% floor; C: 39 points below the team rate of 56% |
| Marketing Qualified to Sales Qualified | 2 | 0 | 0% | D: only 2 records, too few to judge |

### (No owner) (2 of 2 transitions flagged)
| Transition | Records old enough | Converted | Conversion | Failed checks |
|---|---|---|---|---|
| Lead to Marketing Qualified | 1 | 1 | 100% | D: only 1 record, too few to judge |
| Marketing Qualified to Sales Qualified | 1 | 0 | 0% | D: only 1 record, too few to judge |

All clear: Hana Moss (3 transitions)

## Rows that need a look
| Row | Owner | Field | Value | What happened |
|---|---|---|---|---|
| 75 | Fay Reed | Date Entered Lead | TBD | Could not read this date. Row not counted. |
| 76 | Gus Lane | Stage dates | (all blank) | No stage dates. Row not counted. |
