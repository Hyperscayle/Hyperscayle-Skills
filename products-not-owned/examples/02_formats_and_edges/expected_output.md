# Product Gap Report

**Summary**
- Rows in file: 11
- Accounts flagged: 7
- Accounts with no flags: 4
- Rows that need a look: 4

**Flags by check**
| Check | Accounts flagged |
|---|---|
| A. Missing a core product | 1 |
| B. Add-on gap | 6 |
| C. Owns fewer than 2 products | 4 |
| D. Add-on without its base | 0 |

**Accounts without each product**
| Product | Accounts without it |
|---|---|
| Platform | 1 |
| Analytics | 5 |
| Automation | 7 |
| Support Plus | 9 |

## Accounts with gaps
| Account | Owns | Does not own | Failed checks |
|---|---|---|---|
| Eta Co | Platform; Analytics | Automation; Support Plus | B: has Platform, no Automation |
| Iota Co | None | Platform; Analytics; Automation; Support Plus | A: missing core product Platform; C: owns 0 products, under 2 |
| Lambda Co | Platform; Support Plus | Analytics; Automation | B: has Platform, no Analytics; B: has Platform, no Automation |
| Mu Co | Platform | Analytics; Automation; Support Plus | B: has Platform, no Analytics; B: has Platform, no Automation; C: owns 1 product, under 2 |
| Same Name | Platform | Analytics; Automation; Support Plus | B: has Platform, no Analytics; B: has Platform, no Automation; C: owns 1 product, under 2 |
| Same Name | Platform; Analytics | Automation; Support Plus | B: has Platform, no Automation |
| Theta Co | Platform | Analytics; Automation; Support Plus | B: has Platform, no Analytics; B: has Platform, no Automation; C: owns 1 product, under 2 |

## Accounts with no flags
| Account | Owns | Does not own | Not checked |
|---|---|---|---|
| (No name, row 6) | Platform; Analytics; Automation | Support Plus | None |
| Kappa Co |  |  | A, B, C, D |
| Nu, Inc | Platform; Analytics; Automation | Support Plus | None |
| Zeta Co | Platform; Analytics; Automation | Support Plus | None |

## Rows that need a look
| Row | Account | Field | Value | What happened |
|---|---|---|---|---|
| 4 | Theta Co | Products Owned | Analytic | Not in the product catalog. Ignored by the checks. |
| 5 | Iota Co | Products Owned | Widgets | Not in the product catalog. Ignored by the checks. |
| 5 | Iota Co | Products Owned | Gadgets | Not in the product catalog. Ignored by the checks. |
| 11 | Mu Co | Products Owned | WIDGETS | Not in the product catalog. Ignored by the checks. |
