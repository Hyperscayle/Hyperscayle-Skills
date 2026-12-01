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
| C. Country not in the target list | 0 |
| D. Revenue under 5,000,000 | 1 |
| E. On the do-not-target list | 1 |

## Companies that miss the profile
| Company | Industry | Employees | Country | Failed checks |
|---|---|---|---|---|
| Example Client Inc | Software | 300 | Canada | E: on the do-not-target list |
| Lakeside Credit | Financial Services | 35 | Canada | B: 35 employees, under 50 |
| Redwood Care | Healthcare | 600 | United States | D: revenue 3,000,000, under 5,000,000 |
| Summit Apparel | Retail | 150 | United States | A: industry is Retail |

## Companies with no flags
| Company | Industry | Employees | Country | Not checked |
|---|---|---|---|---|
| Cobalt Systems | Software | 5k | United States | B |
| Harbor Software | Software | 250 | United States | None |

## Rows that need a look
| Row | Company | Field | Value | What happened |
|---|---|---|---|---|
| 7 | Cobalt Systems | Number of employees | 5k | Could not read this number. Check B skipped. |
