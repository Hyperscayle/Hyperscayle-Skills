# Lifecycle Leak Report

As of 2026-11-24

**Summary**
- Rows in file: 6
- Closed records skipped: 1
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
| E. Moved backwards | 1 |

## Flagged records by owner

### Dana Cole (2 of 3 open records flagged)
| Record | Stage | Failed checks |
|---|---|---|
| a@example.test | Lead | A: 54 days in Lead |
| f@example.test | Lead | A: 54 days in Lead; E: now Lead, reached Marketing Qualified |

### Eli Park (1 of 2 open records flagged)
| Record | Stage | Failed checks |
|---|---|---|
| c@example.test | Sales Qualified | C: skipped Marketing Qualified |

## Rows that need a look
None.
