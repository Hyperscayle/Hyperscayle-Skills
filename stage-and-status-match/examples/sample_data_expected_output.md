# Stage and Status Match Report

**Summary**
- Rows in file: 30
- Records checked: 27
- Records flagged: 9
- Records not checked: 3
- Rows that need a look: 6
- Checks skipped: None

**Flags by check**
| Check | Records flagged |
|---|---|
| A. Status does not fit the stage | 6 |
| B. Closed status with no closed date | 5 |
| C. Open status with a closed date | 2 |

## Flagged records by owner

### Avery Cole (1 of 5 checked records flagged)
| Record | Stage | Status | Failed checks |
|---|---|---|---|
| Fabrikam Pilot | Negotiation | Won | A: status Won does not fit Negotiation; B: status Won has no closed date |

### Blake Singh (3 of 5 checked records flagged)
| Record | Stage | Status | Failed checks |
|---|---|---|---|
| Adatum Platform | Closed Won | Open | A: status Open does not fit Closed Won; C: status Open has a closed date |
| Proseware Rollout | Closed Lost | Won | A: status Won does not fit Closed Lost; B: status Won has no closed date |
| Wingtip, Inc. Renewal | Qualified | On Hold | C: status On Hold has a closed date |

### Casey Ortiz (2 of 5 checked records flagged)
| Record | Stage | Status | Failed checks |
|---|---|---|---|
| Margie Travel | Closed Won | Won | B: status Won has no closed date |
| Trey Research | Proposal | Lost | A: status Lost does not fit Proposal |

### Ellis Ward (2 of 7 checked records flagged)
| Record | Stage | Status | Failed checks |
|---|---|---|---|
| Graphic Design Institute | Proposal | Won | A: status Won does not fit Proposal |
| Relecloud Phase 2 | Closed Lost | Lost | B: status Lost has no closed date |

### (No owner) (1 of 2 checked records flagged)
| Record | Stage | Status | Failed checks |
|---|---|---|---|
| Bellows College | Closed Won | Lost | A: status Lost does not fit Closed Won; B: status Lost has no closed date |

All clear: Devon Park (3 checked records)

## Records not checked
| Row | Record | Owner | Why |
|---|---|---|---|
| 16 | Woodgrove Bank | Devon Park | No status |
| 17 | Blue Yonder | Devon Park | No stage |
| 29 | Tailwind Cycles | (No owner) | No stage and no status |

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 13 | Humongous Deal | Casey Ortiz | Stage | Discovery | This stage is not in your stage list. Check A skipped. |
| 15 | Alpine Ski | Devon Park | Closed Date | TBD | Could not read this date. Checks B and C skipped. |
| 27 | Consolidated Messenger | Casey Ortiz | Closed Date | Q1 2027 | Could not read this date. Checks B and C skipped. |
| 28 | Munson Pickles | Devon Park | Closed Date | 31/12/2026 | Could not read this date. Checks B and C skipped. |
| 30 | Lamna Healthcare | Ellis Ward | Stage | Closed-Won | This stage is not in your stage list. Check A skipped. |
| 31 | Fabrikam Support | Ellis Ward | Closed Date | 46300 | Could not read this date. Checks B and C skipped. |
