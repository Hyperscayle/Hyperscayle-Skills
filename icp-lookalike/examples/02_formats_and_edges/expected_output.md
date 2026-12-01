# ICP Fit Report

**Summary**
- Rows in file: 14
- Companies flagged: 8
- Companies with no flags: 6
- Rows that need a look: 5

**Flags by check**
| Check | Companies flagged |
|---|---|
| A. Industry not in the target list | 2 |
| B. Employees outside 50 to 1,000 | 3 |
| C. Country not in the target list | 1 |
| D. Revenue under 5,000,000 | 2 |
| E. On the do-not-target list | 1 |

## Companies that miss the profile
| Company | Industry | Employees | Country | Failed checks |
|---|---|---|---|---|
| Alpha One | software | 1,200 | united states | B: 1,200 employees, over 1,000 |
| Beta Two | Software | 1,000 | USA | C: country is USA |
| Delta Four | Software | 2.5 | Canada | D: revenue 0, under 5,000,000 |
| example client inc | Software | 100 | Canada | E: on the do-not-target list |
| Gamma Three | Healthcare | 1 | Canada | B: 1 employee, under 50; D: revenue 4,999,999.50, under 5,000,000 |
| Iota Nine | Software Services | 100 | Canada | A: industry is Software Services |
| Lambda Eleven | Software | 0 | Canada | B: 0 employees, under 50 |
| Same Name | Retail | 100 | Canada | A: industry is Retail |

## Companies with no flags
| Company | Industry | Employees | Country | Not checked |
|---|---|---|---|---|
| Epsilon Five | Software | 1k | Canada | B, D |
| Eta Seven |  | 100 |  | A, C |
| Kappa Ten | Software | 5 0 | Canada | None |
| Same Name | Software | 100 | Canada | None |
| Theta Eight | Financial Services |  | Canada | B, D |
| Zeta Six | Software | -5 | Canada | B, D |

## Rows that need a look
| Row | Company | Field | Value | What happened |
|---|---|---|---|---|
| 5 | Delta Four | Employees | 2.5 | Could not read this number. Check B skipped. |
| 6 | Epsilon Five | Employees | 1k | Could not read this number. Check B skipped. |
| 6 | Epsilon Five | Annual Revenue | n/a | Could not read this number. Check D skipped. |
| 7 | Zeta Six | Employees | -5 | Could not read this number. Check B skipped. |
| 7 | Zeta Six | Annual Revenue | -1 | Could not read this number. Check D skipped. |
