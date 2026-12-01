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
| B. Missing entry date | 1 |
| C. Skipped stage | 0 |
| D. Dates out of order | 1 |
| E. Moved backwards | 0 |

## Flagged records by owner

### Fay Reed (1 of 3 open records flagged)
| Record | Stage | Failed checks |
|---|---|---|
| h@example.test | Marketing Qualified | B: no entry date for Marketing Qualified |

### Gus Hale (2 of 2 open records flagged)
| Record | Stage | Failed checks |
|---|---|---|
| i@example.test | Sales Qualified | A: 40 days in Sales Qualified; D: Sales Qualified dated before Marketing Qualified |
| j@example.test | Opportunity | A: 65 days in Opportunity |

## Rows that need a look
None.
