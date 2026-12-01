# Lifecycle Leak Report

As of 2026-11-24

**Summary**
- Rows in file: 11
- Closed records skipped: 0
- Open records reviewed: 9
- Records flagged: 2
- Rows that need a look: 6

**Flags by check**
| Check | Records flagged |
|---|---|
| A. Stuck in stage 30+ days | 2 |
| B. Missing entry date | 0 |
| C. Skipped stage | 0 |
| D. Dates out of order | 0 |
| E. Moved backwards | 0 |

## Flagged records by owner

### Gus Hale (1 of 6 open records flagged)
| Record | Stage | Failed checks |
|---|---|---|
| Orca Oak | Lead | A: 52 days in Lead |

### Hana Ito (1 of 3 open records flagged)
| Record | Stage | Failed checks |
|---|---|---|
| Umber Unit | Lead | A: 35 days in Lead |

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 4 | Pike Pond | Gus Hale | Date Entered Lead | TBD | Could not read this date. Treated as unknown. |
| 5 | Quill Quay | Gus Hale | Date Entered Marketing Qualified | Q1 2027 | Could not read this date. Treated as unknown. |
| 6 | Rook Ridge | Hana Ito | Lifecycle Stage | (blank) | Could not tell which stage this record is in. No checks run. |
| 7 | Sage Shore | Hana Ito | Lifecycle Stage | Subscriber | This stage is not in your stage list or closed list. No checks run. |
| 8 | Tern Tide | Hana Ito | Date Entered Marketing Qualified | 46300 | Could not read this date. Treated as unknown. |
| 10 | Vale View | Hana Ito | Date Entered Lead | 31/12/2026 | Could not read this date. Treated as unknown. |
