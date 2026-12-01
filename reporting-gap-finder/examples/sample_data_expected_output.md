# Reporting Gap Finder Report

**Summary**
- Rows in file: 31
- Rows checked: 30
- Rows flagged: 9
- Rows not checked: 1
- Rows that need a look: 2
- Topics with no report: 1 of 5
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. No owner | 2 |
| B. Not run recently | 5 |
| C. No description | 3 |
| D. Duplicate report name | 2 |
| E. Not on a dashboard | 4 |
| F. Required topic with no report | 1 |

## Flagged rows
| Row | Report | Owner | Failed checks |
|---|---|---|---|
| 7 | Win Rate by Source | Ben Ortiz | B: last run 2026-08-20, 96 days ago (limit 90); E: not on any dashboard |
| 12 | MQL to SQL Conversion | Cara Lim | C: no description |
| 13 | Campaign Spend | Cara Lim | B: last run 2026-07-15, 132 days ago (limit 90) |
| 14 | Webinar Attendees | Cara Lim | B: no run date logged; E: not on any dashboard |
| 18 | Renewals Due 90 Days | Eli Park | D: same name as row 19 |
| 19 | Renewals Due 90 Days | Eli Park | D: same name as row 18 |
| 21 | Support Tickets by Account | (none) | A: no owner |
| 23 | Quarterly Board Pack | (none) | A: no owner; B: last run 2026-05-01, 207 days ago (limit 90); C: no description; E: not on any dashboard |
| 28 | Untitled Report | Dan Wu | B: last run 2026-03-02, 267 days ago (limit 90); C: no description; E: not on any dashboard |

## Topic gaps
| Topic | Phrases searched |
|---|---|
| churn | churn, retention |

## Rows not checked
| Row | Why |
|---|---|
| 29 | No report name |

## Rows that need a look
| Row | Report | Field | Value | What happened |
|---|---|---|---|---|
| 31 | Stage Duration | Last Run Date | not-a-date | Could not read this date. Check B skipped. |
| 32 | Source Attribution | Last Run Date | 2027-01-05 | Date is after the as of date. Check B skipped. |
