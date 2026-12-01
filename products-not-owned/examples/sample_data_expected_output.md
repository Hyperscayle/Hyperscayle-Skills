# Product Gap Report

**Summary**
- Rows in file: 40
- Accounts flagged: 29
- Accounts with no flags: 11
- Rows that need a look: 2

**Flags by check**
| Check | Accounts flagged |
|---|---|
| A. Missing a core product | 9 |
| B. Add-on gap | 20 |
| C. Owns fewer than 2 products | 11 |
| D. Add-on without its base | 7 |

**Accounts without each product**
| Product | Accounts without it |
|---|---|
| Platform | 9 |
| Analytics | 15 |
| Automation | 22 |
| Support Plus | 24 |

## Accounts with gaps
| Account | Owns | Does not own | Failed checks |
|---|---|---|---|
| (No name, row 32) | Platform; Analytics | Automation; Support Plus | B: has Platform, no Automation |
| Amber Wave Media | Platform; Analytics | Automation; Support Plus | B: has Platform, no Automation |
| Birchwood Partners | Platform; Analytics | Automation; Support Plus | B: has Platform, no Automation |
| Bluebell Pharmacy | Support Plus | Platform; Analytics; Automation | A: missing core product Platform; C: owns 1 product, under 2 |
| Cedar Point Hotels | Platform; Automation | Analytics; Support Plus | B: has Platform, no Analytics |
| Cobalt Freight | Platform | Analytics; Automation; Support Plus | B: has Platform, no Analytics; B: has Platform, no Automation; C: owns 1 product, under 2 |
| Dunes Hospitality | Analytics; Automation | Platform; Support Plus | A: missing core product Platform; D: has Analytics, no Platform; D: has Automation, no Platform |
| Elmstead Group | Platform; Automation | Analytics; Support Plus | B: has Platform, no Analytics |
| Fernhill Health | Platform; Analytics; Support Plus | Automation | B: has Platform, no Automation |
| Foxhollow Vineyards | Analytics | Platform; Automation; Support Plus | A: missing core product Platform; C: owns 1 product, under 2; D: has Analytics, no Platform |
| Gable End Homes | Platform; Support Plus | Analytics; Automation | B: has Platform, no Analytics; B: has Platform, no Automation |
| Granite Works | Support Plus | Platform; Analytics; Automation | A: missing core product Platform; C: owns 1 product, under 2 |
| Ivory Tower Legal | Analytics | Platform; Automation; Support Plus | A: missing core product Platform; C: owns 1 product, under 2; D: has Analytics, no Platform |
| Jade Garden Foods | Platform | Analytics; Automation; Support Plus | B: has Platform, no Analytics; B: has Platform, no Automation; C: owns 1 product, under 2 |
| Juniper Logistics | Platform; Support Plus | Analytics; Automation | B: has Platform, no Analytics; B: has Platform, no Automation |
| Keystone Surveyors | Automation | Platform; Analytics; Support Plus | A: missing core product Platform; C: owns 1 product, under 2; D: has Automation, no Platform |
| Kingfisher Foods | Platform; Analytics | Automation; Support Plus | B: has Platform, no Automation |
| Lakeside Dental | Automation | Platform; Analytics; Support Plus | A: missing core product Platform; C: owns 1 product, under 2; D: has Automation, no Platform |
| Lantern Labs | Platform; Analytics | Automation; Support Plus | B: has Platform, no Automation |
| Northwind Trading | Platform | Analytics; Automation; Support Plus | B: has Platform, no Analytics; B: has Platform, no Automation; C: owns 1 product, under 2 |
| Oakridge Schools | Platform; Analytics; Support Plus | Automation | B: has Platform, no Automation |
| Quill Publishing | Platform | Analytics; Automation; Support Plus | B: has Platform, no Analytics; B: has Platform, no Automation; C: owns 1 product, under 2 |
| Redwood Builders | Platform; Automation; Support Plus | Analytics | B: has Platform, no Analytics |
| Sable Insurance | Analytics; Support Plus | Platform; Automation | A: missing core product Platform; D: has Analytics, no Platform |
| Tallgrass Farms | Platform; Analytics | Automation; Support Plus | B: has Platform, no Automation |
| Underhill Studio | Platform; Analytics | Automation; Support Plus | B: has Platform, no Automation |
| Willow Creek Bank | Platform | Analytics; Automation; Support Plus | B: has Platform, no Analytics; B: has Platform, no Automation; C: owns 1 product, under 2 |
| Xylo Interactive | Automation; Support Plus | Platform; Analytics | A: missing core product Platform; D: has Automation, no Platform |
| Zephyr Air | Platform; Analytics | Automation; Support Plus | B: has Platform, no Automation |

## Accounts with no flags
| Account | Owns | Does not own | Not checked |
|---|---|---|---|
| Acorn Supply | Platform; Analytics; Automation; Support Plus | None | None |
| Driftwood Marine | Platform; Analytics; Automation | Support Plus | None |
| Eastgate Motors | Platform; Analytics; Automation; Support Plus | None | None |
| Harbor Point Capital | Platform; Analytics; Automation | Support Plus | None |
| Hearthstone Dining |  |  | A, B, C, D |
| Iris Medical Group | Platform; Analytics; Automation | Support Plus | None |
| Maple Row Realty | Platform; Analytics; Automation; Support Plus | None | None |
| Meadowlark Co | Platform; Analytics; Automation; Support Plus | None | None |
| Pinegrove Energy |  |  | A, B, C, D |
| Vista Ridge Clinics | Platform; Analytics; Automation | Support Plus | None |
| Yellowstone Outfitters | Platform; Analytics; Automation; Support Plus | None | None |

## Rows that need a look
| Row | Account | Field | Value | What happened |
|---|---|---|---|---|
| 18 | Quill Publishing | Products Owned | Analytic | Not in the product catalog. Ignored by the checks. |
| 28 | Amber Wave Media | Products Owned | Widgets | Not in the product catalog. Ignored by the checks. |
