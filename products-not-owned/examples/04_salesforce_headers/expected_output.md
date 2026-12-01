# Product Gap Report

**Summary**
- Rows in file: 5
- Accounts flagged: 4
- Accounts with no flags: 1
- Rows that need a look: 1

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
| Support Plus | 3 |

## Accounts with gaps
| Account | Owns | Does not own | Failed checks |
|---|---|---|---|
| Lark Dental | Support Plus | Platform; Analytics; Automation | A: missing core product Platform; C: owns 1 product, under 2 |
| Moss Capital | Analytics; Automation | Platform; Support Plus | A: missing core product Platform; D: has Analytics, no Platform; D: has Automation, no Platform |
| Nest Realty | Platform | Analytics; Automation; Support Plus | B: has Platform, no Analytics; B: has Platform, no Automation; C: owns 1 product, under 2 |
| Oriel Group | Platform; Analytics; Support Plus | Automation | B: has Platform, no Automation |

## Accounts with no flags
| Account | Owns | Does not own | Not checked |
|---|---|---|---|
| Knoll, Reed and Co | Platform; Analytics; Automation | Support Plus | None |

## Rows that need a look
| Row | Account | Field | Value | What happened |
|---|---|---|---|---|
| 5 | Nest Realty | Products Owned | Analytic | Not in the product catalog. Ignored by the checks. |
