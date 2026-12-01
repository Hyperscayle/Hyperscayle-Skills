# Funnel Conversion Report

As of 2026-11-24

Only records that entered a stage 30 or more days ago count toward that stage's conversion.

**Summary**
- Rows in file: 15
- Records in the funnel: 10
- Transitions flagged: 2
- Owners flagged: 3
- Rows that need a look: 5

**Flags by check**
| Check | Flags raised |
|---|---|
| A. Team conversion below the floor | 1 |
| B. Owner conversion below the floor | 1 |
| C. Owner more than 20 points below the team | 0 |
| D. Too few records to judge | 3 |
| E. More than 10% of records skipped the stage | 0 |

## Conversion by stage
| Transition | Records old enough | Converted | Conversion | Floor | Flags |
|---|---|---|---|---|---|
| Lead to Marketing Qualified | 8 | 6 | 75% | 20% | Pass |
| Marketing Qualified to Sales Qualified | 5 | 0 | 0% | 40% | A: below the 40% floor |
| Sales Qualified to Opportunity | 0 | 0 | n/a | 50% | D: only 0 records, too few to judge |

## Flagged owners

### Dana Cole (1 of 2 transitions flagged)
| Transition | Records old enough | Converted | Conversion | Failed checks |
|---|---|---|---|---|
| Marketing Qualified to Sales Qualified | 5 | 0 | 0% | B: below the 40% floor |

### Eli Park (1 of 1 transition flagged)
| Transition | Records old enough | Converted | Conversion | Failed checks |
|---|---|---|---|---|
| Lead to Marketing Qualified | 1 | 1 | 100% | D: only 1 record, too few to judge |

### (No owner) (1 of 1 transition flagged)
| Transition | Records old enough | Converted | Conversion | Failed checks |
|---|---|---|---|---|
| Lead to Marketing Qualified | 1 | 0 | 0% | D: only 1 record, too few to judge |

## Rows that need a look
| Row | Owner | Field | Value | What happened |
|---|---|---|---|---|
| 7 | Dana Cole | Date Entered Marketing Qualified | 46300 | Could not read this date. Row not counted. |
| 8 | Dana Cole | Date Entered Marketing Qualified | Q1 2027 | Could not read this date. Row not counted. |
| 9 | Dana Cole | Date Entered Lead | 31/12/2026 | Could not read this date. Row not counted. |
| 11 | Dana Cole | Stage dates | (all blank) | No stage dates. Row not counted. |
| 13 | (No owner) | Stage dates | (all blank) | No stage dates. Row not counted. |
