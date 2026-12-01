# Pipeline Hygiene Report

As of 2026-11-24

**Summary**
- Rows in file: 8
- Closed deals skipped: 2
- Open deals reviewed: 6
- Deals flagged: 4
- Rows that need a look: 1

**Flags by check**
| Check | Deals flagged |
|---|---|
| A. Close date in the past | 0 |
| B. No activity in 14+ days | 0 |
| C. Missing amount or close date | 4 |
| D. Late stage, no contacts | 0 |
| E. Close date moved more than 2 times | 0 |

## Flagged deals by owner

### Ava Chen (2 of 2 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Cobalt Freight | Qualified To Buy | C: no amount |
| Dune Outdoor | Qualified To Buy | C: amount is 0 |

### Ben Ortiz (2 of 4 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Ember Studios | Presentation Scheduled | C: amount is 0 |
| Hollow Pine | Contract Sent | C: no amount, no close date |

## Rows that need a look
| Row | Deal | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 8 | Gale Energy | Ben Ortiz | Amount | n/a | Could not read this amount. Amount part of check C skipped. |
