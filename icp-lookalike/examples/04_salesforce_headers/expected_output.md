# ICP Fit Report

**Summary**
- Rows in file: 6
- Companies flagged: 4
- Companies with no flags: 2
- Rows that need a look: 1

**Flags by check**
| Check | Companies flagged |
|---|---|
| A. Industry not in the target list | 1 |
| B. Employees outside 50 to 1,000 | 1 |
| C. Country not in the target list | 1 |
| D. Revenue under 5,000,000 | 0 |
| E. On the do-not-target list | 1 |

## Companies that miss the profile
| Company | Industry | Employees | Country | Failed checks |
|---|---|---|---|---|
| Example Client Inc | Healthcare | 100 | United States | E: on the do-not-target list |
| Prairie Finance | Financial Services | 1200 | Canada | B: 1,200 employees, over 1,000 |
| Ridge Motors | Automotive | 500 | United States | A: industry is Automotive |
| Willow Health | Healthcare | 90 | Germany | C: country is Germany |

## Companies with no flags
| Company | Industry | Employees | Country | Not checked |
|---|---|---|---|---|
| Delta Cloud | Software | 80 | Canada | D |
| Granite Software | Software | 400 | United States | None |

## Rows that need a look
| Row | Company | Field | Value | What happened |
|---|---|---|---|---|
| 7 | Delta Cloud | Annual Revenue | $4.5M | Could not read this number. Check D skipped. |
