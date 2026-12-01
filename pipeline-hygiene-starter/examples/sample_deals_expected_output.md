# Pipeline Hygiene Report

As of 2026-11-24

**Summary**
- Rows in file: 41
- Closed deals skipped: 6
- Open deals reviewed: 34
- Deals flagged: 21
- Rows that need a look: 5

**Flags by check**
| Check | Deals flagged |
|---|---|
| A. Close date in the past | 7 |
| B. No activity in 14+ days | 9 |
| C. Missing amount or close date | 5 |
| D. Late stage, no contacts | 5 |
| E. Close date moved more than 2 times | 4 |

## Flagged deals by owner

### Elena Ruiz (3 of 6 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Juniper Wealth Advisors | Qualified To Buy | A: close date 2026-11-15; C: amount is 0 |
| Meridian Biotech | Contract Sent | A: close date 2026-10-31; B: no activity in 35 days; E: close date moved 3 times |
| Thornbury Accounting | Decision Maker Bought-In | B: no activity in 19 days; D: late stage, 0 contacts |

### Jordan Avery (5 of 7 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Bluefin Logistics Expansion | Presentation Scheduled | A: close date 2026-10-30 |
| Copperline Media New Logo | Qualified To Buy | B: no activity in 53 days |
| Harbor Point Clinics | Decision Maker Bought-In | D: late stage, 0 contacts |
| Lumen Street Retail | Qualified To Buy | B: no activity in 14 days |
| Tallgrass Foods Pilot | Appointment Scheduled | C: no amount |

### Marcus Bell (5 of 7 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Brightwater Utilities | Contract Sent | E: close date moved 4 times |
| Cedar Hollow Resorts | Qualified To Buy | A: close date 2026-11-20 |
| Coastal Freight Co | Presentation Scheduled | C: no close date |
| Oakhurst Veterinary | Decision Maker Bought-In | D: late stage, 0 contacts |
| Vantage Point Realty | Appointment Scheduled | B: no activity in 54 days; C: no amount, no close date |

### Priya Natarajan (4 of 7 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Kestrel Aviation Parts | Qualified To Buy | C: amount is 0 |
| Orchard Health Systems | Contract Sent | A: close date 2026-11-01; B: no activity in 70 days; D: late stage, 0 contacts; E: close date moved 5 times |
| Silverline Credit Union | Presentation Scheduled | E: close date moved 3 times |
| Summit Ridge Schools | Decision Maker Bought-In | B: no activity logged, created 140 days ago |

### Sam Okafor (3 of 6 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Crescent Moon Studios | Appointment Scheduled | B: no activity in 84 days |
| Lakeshore Fitness Clubs | Qualified To Buy | A: close date 2026-11-23 |
| Pioneer Ag Supply | Contract Sent | D: late stage, 0 contacts |

### (No owner) (1 of 1 open deal flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Hawthorne Manufacturing | Qualified To Buy | A: close date 2026-11-12; B: no activity in 25 days |

## Rows that need a look
| Row | Deal | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 16 | Pinecrest Property Mgmt | Priya Natarajan | Close Date | TBD | Could not read this date. Check A skipped. |
| 25 | Quarry Lane Partners | Marcus Bell | Last Activity Date | 46300 | Could not read this date. Check B skipped. |
| 32 | Glenview Senior Living | Elena Ruiz | Close Date | 25/12/2026 | Could not read this date. Check A skipped. |
| 39 | Willow Creek Wineries | Sam Okafor | Amount | TBD | Could not read this amount. Amount part of check C skipped. |
| 41 | Foxglove Software | Sam Okafor | Deal Stage | (blank) | Could not tell if this deal is open or closed. No checks run. |
