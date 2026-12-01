# ICP Fit Report

**Summary**
- Rows in file: 40
- Companies flagged: 18
- Companies with no flags: 22
- Rows that need a look: 2

**Flags by check**
| Check | Companies flagged |
|---|---|
| A. Industry not in the target list | 5 |
| B. Employees outside 50 to 1,000 | 6 |
| C. Country not in the target list | 4 |
| D. Revenue under 5,000,000 | 5 |
| E. On the do-not-target list | 1 |

## Companies that miss the profile
| Company | Industry | Employees | Country | Failed checks |
|---|---|---|---|---|
| Alder Insurance | Financial Services | 180 | Australia | C: country is Australia |
| Beacon Labs | Healthcare | 260 | Germany | C: country is Germany |
| Copperline Systems | Software | 75 | USA | C: country is USA |
| Dunmore Capital | Financial Services | 110 | United States | D: revenue 4,999,999, under 5,000,000 |
| Echo Analytics | Software | 400 | United States | D: revenue 0, under 5,000,000 |
| Example Client Inc | Software | 350 | United States | E: on the do-not-target list |
| Hollis Brokerage | Financial Services | 1,100 | United States | B: 1,100 employees, over 1,000 |
| Orchard Apps | Software | 12 | United States | B: 12 employees, under 50; D: revenue 900,000, under 5,000,000 |
| Pinecrest Credit Union | Financial Services | 30 | Canada | B: 30 employees, under 50; D: revenue 4,200,000, under 5,000,000 |
| Quarry Logistics | Transportation | 640 | United States | A: industry is Transportation |
| Riverbend Retail | Retail | 300 | United States | A: industry is Retail |
| Sandstone Mining | Mining | 800 | Canada | A: industry is Mining |
| Tidewater Foods | Food and Beverage | 220 | United States | A: industry is Food and Beverage |
| Union Square Media | Media | 90 | United States | A: industry is Media |
| Vantage Robotics | Software | 1500 | United States | B: 1,500 employees, over 1,000 |
| Westfield Bank | Financial Services | 2400 | United States | B: 2,400 employees, over 1,000 |
| Yarrow Dental | Healthcare | 45 | Canada | B: 45 employees, under 50; D: revenue 3,900,000, under 5,000,000 |
| Zenith Software | Software | 300 | United Kingdom | C: country is United Kingdom |

## Companies with no flags
| Company | Industry | Employees | Country | Not checked |
|---|---|---|---|---|
| (No name, row 40) | Software | 120 | United States | E |
| Brightpath Software | Software | 140 | United States | None |
| Cascade Payments | Financial Services | 320 | United States | None |
| Evergreen Clinics | Healthcare | 780 | Canada | None |
| Fieldstone Analytics | Software | 65 | United States | None |
| Foxglove Health | Healthcare | 150 | Canada | None |
| Garnet Software | software | 200 | united states | None |
| Goldleaf Insurance | Financial Services | 950 | United States | None |
| Harborview Medical | Healthcare | 410 | United States | None |
| Inlet Biotech | Healthcare | 60 | United States | None |
| Ironbridge Security | Software | 210 | Canada | None |
| Jasper Cloud | Software | 50+ | United States | B |
| Juniper Lending | Financial Services | 88 | United States | None |
| Kestrel Pay | Financial Services | 230 | Canada | D |
| Keystone Health Tech | Healthcare | 130 | United States | None |
| Larkspur Care | Healthcare |  | Canada | B, D |
| Lumen Cloud | Software | 500 | Canada | None |
| Marlin Software |  | 180 | United States | A |
| Meridian Wealth | Financial Services | 50 | United States | None |
| Northgate Pharma | Healthcare | 1000 | United States | None |
| Nova Financial | Financial Services | 95 |  | C |
| Opal Medical | Healthcare | 340 | United States | None |

## Rows that need a look
| Row | Company | Field | Value | What happened |
|---|---|---|---|---|
| 35 | Jasper Cloud | Employees | 50+ | Could not read this number. Check B skipped. |
| 36 | Kestrel Pay | Annual Revenue | 5M | Could not read this number. Check D skipped. |
