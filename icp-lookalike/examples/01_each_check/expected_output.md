# ICP Fit Report

**Summary**
- Rows in file: 13
- Companies flagged: 7
- Companies with no flags: 6
- Rows that need a look: 2

**Flags by check**
| Check | Companies flagged |
|---|---|
| A. Industry not in the target list | 2 |
| B. Employees outside 50 to 1,000 | 3 |
| C. Country not in the target list | 2 |
| D. Revenue under 5,000,000 | 2 |
| E. On the do-not-target list | 1 |

## Companies that miss the profile
| Company | Industry | Employees | Country | Failed checks |
|---|---|---|---|---|
| Elm Clinic | Healthcare | 200 | Canada | D: revenue 4,999,999, under 5,000,000 |
| Example Client Inc | Software | 500 | United States | E: on the do-not-target list |
| Giant Systems | Software | 1001 | United States | B: 1,001 employees, over 1,000 |
| Maple Bank | Financial Services | 400 | United Kingdom | C: country is United Kingdom |
| Oak Retail | Retail | 300 | United States | A: industry is Retail |
| Pine Foods | Manufacturing | 40 | Mexico | A: industry is Manufacturing; B: 40 employees, under 50; C: country is Mexico; D: revenue 2,000,000, under 5,000,000 |
| Tiny Apps | Software | 20 | United States | B: 20 employees, under 50 |

## Companies with no flags
| Company | Industry | Employees | Country | Not checked |
|---|---|---|---|---|
| (No name, row 12) | Software | 200 | United States | E |
| Ash Data | Software | 50+ | United States | B |
| Birch Capital | Financial Services | 50 | Canada | None |
| Cedar Health | Healthcare | 1000 | United States | None |
| Fir Logistics | Software | 300 | Canada | D |
| Northwind Labs | Software | 120 | United States | None |

## Rows that need a look
| Row | Company | Field | Value | What happened |
|---|---|---|---|---|
| 13 | Ash Data | Employees | 50+ | Could not read this number. Check B skipped. |
| 14 | Fir Logistics | Annual Revenue | 5M | Could not read this number. Check D skipped. |
