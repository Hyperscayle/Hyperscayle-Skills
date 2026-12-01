# Product Gap Report

**Summary**
- Rows in file: 7
- Accounts flagged: 4
- Accounts with no flags: 3
- Rows that need a look: 1

**Flags by check**
| Check | Accounts flagged |
|---|---|
| A. Missing a core product | Skipped, no core products set |
| B. Add-on gap | 2 |
| C. Owns too few products | Skipped, no minimum set |
| D. Add-on without its base | 2 |

**Accounts without each product**
| Product | Accounts without it |
|---|---|
| Core | 2 |
| Pro | 2 |
| Mobile | 2 |

## Accounts with gaps
| Account | Owns | Does not own | Failed checks |
|---|---|---|---|
| (No name, row 7) | Core; Pro | Mobile | B: has Core, no Mobile |
| Pulse Ltd | Core | Pro; Mobile | B: has Core, no Pro; B: has Core, no Mobile |
| Quartz Ltd | Pro; Mobile | Core | D: has Pro, no Core; D: has Mobile, no Core |
| Ridge Ltd | Mobile | Core; Pro | D: has Mobile, no Core |

## Accounts with no flags
| Account | Owns | Does not own | Not checked |
|---|---|---|---|
| Orbit Ltd | Core; Pro; Mobile | None | None |
| Summit Ltd |  |  | B, D |
| Tarn Ltd | Core; Pro; Mobile | None | None |

## Rows that need a look
| Row | Account | Field | Value | What happened |
|---|---|---|---|---|
| 8 | Tarn Ltd | Holdings | Extra | Not in the product catalog. Ignored by the checks. |
