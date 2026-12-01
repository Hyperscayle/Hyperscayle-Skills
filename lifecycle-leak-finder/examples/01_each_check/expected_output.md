# Lifecycle Leak Report

As of 2026-11-24

**Summary**
- Rows in file: 14
- Closed records skipped: 2
- Open records reviewed: 12
- Records flagged: 7
- Rows that need a look: 0

**Flags by check**
| Check | Records flagged |
|---|---|
| A. Stuck in stage 30+ days | 4 |
| B. Missing entry date | 1 |
| C. Skipped stage | 1 |
| D. Dates out of order | 1 |
| E. Moved backwards | 1 |

## Flagged records by owner

### Dana Cole (3 of 4 open records flagged)
| Record | Stage | Failed checks |
|---|---|---|
| Acme Alpha | Lead | A: 84 days in Lead |
| Cedar Gamma | Lead | A: 30 days in Lead |
| Hotel Hawk | Lead | A: 54 days in Lead; E: now Lead, reached Marketing Qualified |

### Eli Park (3 of 4 open records flagged)
| Record | Stage | Failed checks |
|---|---|---|
| Echo Epsilon | Opportunity | C: skipped Marketing Qualified |
| Foxtrot Finch | Marketing Qualified | B: no entry date for Marketing Qualified |
| Golf Gamma | Opportunity | D: Sales Qualified dated before Marketing Qualified |

### (No owner) (1 of 1 open record flagged)
| Record | Stage | Failed checks |
|---|---|---|
| Mike Moon | Lead | A: 70 days in Lead |

All clear: Fay Reed (3 open records)

## Rows that need a look
None.
