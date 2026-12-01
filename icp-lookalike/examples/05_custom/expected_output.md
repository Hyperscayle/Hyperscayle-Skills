# ICP Fit Report

**Summary**
- Rows in file: 8
- Companies flagged: 3
- Companies with no flags: 5
- Rows that need a look: 1

**Flags by check**
| Check | Companies flagged |
|---|---|
| A. Industry not in the target list | Skipped, no target industries set |
| B. Employees over 500 | 1 |
| C. Country not in the target list | 1 |
| D. Revenue under the minimum | Skipped, no revenue minimum set |
| E. On the do-not-target list | 1 |

## Companies that miss the profile
| Company | Industry | Employees | Country | Failed checks |
|---|---|---|---|---|
| Acme Rival |  | 50 | Germany | E: on the do-not-target list |
| Lyon Parts |  | 501 | France | B: 501 employees, over 500 |
| Madrid Labs |  | 120 | Spain | C: country is Spain |

## Companies with no flags
| Company | Industry | Employees | Country | Not checked |
|---|---|---|---|---|
| Berlin Works |  | 300 | Germany | None |
| Hamburg Co |  | about 200 | Germany | B |
| Munich Tools |  |  | Germany | B |
| Nice Cafe |  | 80 |  | C |
| Paris Studio |  | 500 | France | None |

## Rows that need a look
| Row | Company | Field | Value | What happened |
|---|---|---|---|---|
| 8 | Hamburg Co | Headcount | about 200 | Could not read this number. Check B skipped. |
