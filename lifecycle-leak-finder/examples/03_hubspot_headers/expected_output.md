# Lifecycle Leak Report

As of 2026-11-24

**Summary**
- Rows in file: 7
- Closed records skipped: 2
- Open records reviewed: 5
- Records flagged: 3
- Rows that need a look: 0

**Flags by check**
| Check | Records flagged |
|---|---|
| A. Stuck in stage 30+ days | 2 |
| B. Missing entry date | 0 |
| C. Skipped stage | 1 |
| D. Dates out of order | 0 |
| E. Moved backwards | 0 |

## Flagged records by owner

### Dana Cole (1 of 2 open records flagged)
| Record | Stage | Failed checks |
|---|---|---|
| ava@example.test | Lead | A: 54 days in Lead |

### Eli Park (2 of 2 open records flagged)
| Record | Stage | Failed checks |
|---|---|---|
| cam@example.test | Sales Qualified Lead | C: skipped Marketing Qualified Lead |
| dee@example.test | Opportunity | A: 54 days in Opportunity |

All clear: (No owner) (1 open record)

## Rows that need a look
None.
