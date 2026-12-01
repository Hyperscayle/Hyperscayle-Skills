# Pipeline Hygiene Report

As of 2026-11-24

**Summary**
- Rows in file: 11
- Closed deals skipped: 0
- Open deals reviewed: 11
- Deals flagged: 4
- Rows that need a look: 3

**Flags by check**
| Check | Deals flagged |
|---|---|
| A. Close date in the past | 2 |
| B. No activity in 14+ days | 3 |
| C. Missing amount or close date | 0 |
| D. Late stage, no contacts | 0 |
| E. Close date moved more than 2 times | 0 |

## Flagged deals by owner

### Cara Diaz (4 of 11 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Lark Goods | Qualified To Buy | A: close date 2026-11-03; B: no activity in 21 days |
| Moss Bank | Qualified To Buy | A: close date 2026-11-01 |
| Reef Travel | Qualified To Buy | B: no activity logged, created 54 days ago |
| Sage Clinic | Qualified To Buy | B: no activity logged |

## Rows that need a look
| Row | Deal | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 7 | Nova Clinic | Cara Diaz | Close Date | 31/12/2026 | Could not read this date. Check A skipped. |
| 8 | Opal Foods | Cara Diaz | Close Date | Q1 2027 | Could not read this date. Check A skipped. |
| 9 | Pike Tools | Cara Diaz | Last Activity Date | 46300 | Could not read this date. Check B skipped. |
