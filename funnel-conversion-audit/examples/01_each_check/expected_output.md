# Funnel Conversion Report

As of 2026-11-24

Only records that entered a stage 30 or more days ago count toward that stage's conversion.

**Summary**
- Rows in file: 24
- Records in the funnel: 22
- Transitions flagged: 2
- Owners flagged: 3
- Rows that need a look: 2

**Flags by check**
| Check | Flags raised |
|---|---|
| A. Team conversion below the floor | 1 |
| B. Owner conversion below the floor | 2 |
| C. Owner more than 20 points below the team | 1 |
| D. Too few records to judge | 4 |
| E. More than 10% of records skipped the stage | 1 |

## Conversion by stage
| Transition | Records old enough | Converted | Conversion | Floor | Flags |
|---|---|---|---|---|---|
| Lead to Marketing Qualified | 19 | 13 | 68% | 20% | Pass |
| Marketing Qualified to Sales Qualified | 11 | 8 | 73% | 40% | E: 15% of records skipped this stage |
| Sales Qualified to Opportunity | 10 | 4 | 40% | 50% | A: below the 50% floor |

## Flagged owners

### Eli Park (3 of 3 transitions flagged)
| Transition | Records old enough | Converted | Conversion | Failed checks |
|---|---|---|---|---|
| Lead to Marketing Qualified | 6 | 1 | 17% | B: below the 20% floor; C: 52 points below the team rate of 68% |
| Marketing Qualified to Sales Qualified | 1 | 1 | 100% | D: only 1 record, too few to judge |
| Sales Qualified to Opportunity | 1 | 0 | 0% | D: only 1 record, too few to judge |

### Fay Reed (1 of 3 transitions flagged)
| Transition | Records old enough | Converted | Conversion | Failed checks |
|---|---|---|---|---|
| Sales Qualified to Opportunity | 5 | 2 | 40% | B: below the 50% floor |

### (No owner) (2 of 2 transitions flagged)
| Transition | Records old enough | Converted | Conversion | Failed checks |
|---|---|---|---|---|
| Lead to Marketing Qualified | 1 | 1 | 100% | D: only 1 record, too few to judge |
| Marketing Qualified to Sales Qualified | 1 | 0 | 0% | D: only 1 record, too few to judge |

All clear: Dana Cole (3 transitions)

Too recent to judge: Hana Moss

## Rows that need a look
| Row | Owner | Field | Value | What happened |
|---|---|---|---|---|
| 24 | Dana Cole | Date Entered Lead | TBD | Could not read this date. Row not counted. |
| 25 | Eli Park | Stage dates | (all blank) | No stage dates. Row not counted. |
