# Product Gap Report

**Summary**
- Rows in file: 7
- Accounts flagged: 4
- Accounts with no flags: 3
- Rows that need a look: 0

**Flags by check**
| Check | Accounts flagged |
|---|---|
| A. Missing a core product | 2 |
| B. Add-on gap | 2 |
| C. Owns fewer than 2 products | 2 |
| D. Add-on without its base | 1 |

**Accounts without each product**
| Product | Accounts without it |
|---|---|
| Platform | 2 |
| Analytics | 2 |
| Automation | 3 |
| Support Plus | 4 |

## Accounts with gaps
| Account | Owns | Does not own | Failed checks |
|---|---|---|---|
| Bravo Co | Platform | Analytics; Automation; Support Plus | B: has Platform, no Analytics; B: has Platform, no Automation; C: owns 1 product, under 2 |
| Charlie Co | Analytics; Automation | Platform; Support Plus | A: missing core product Platform; D: has Analytics, no Platform; D: has Automation, no Platform |
| Delta Co | Platform; Analytics | Automation; Support Plus | B: has Platform, no Automation |
| Echo Co | Support Plus | Platform; Analytics; Automation | A: missing core product Platform; C: owns 1 product, under 2 |

## Accounts with no flags
| Account | Owns | Does not own | Not checked |
|---|---|---|---|
| Alpha Co | Platform; Analytics; Automation; Support Plus | None | None |
| Foxtrot Co |  |  | A, B, C, D |
| Golf Co | Platform; Analytics; Automation | Support Plus | None |

## Rows that need a look
None.
