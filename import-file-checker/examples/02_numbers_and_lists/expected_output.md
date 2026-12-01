# Import File Report

**Summary**
- Rows in file: 8
- Records flagged: 4
- Records with no flags: 4
- Rows that need a look: 0

**Flags by check**
| Check | Records flagged |
|---|---|
| A. Blank required field | 0 |
| B. Duplicate key | 0 |
| C. Unreadable date | 1 |
| D. Unreadable number | 3 |
| E. Value not on list | 2 |

**Problems by field**
| Field | Records affected | Checks |
|---|---|---|
| Amount | 3 | D |
| Lifecycle Stage | 2 | E |
| Create Date | 1 | C |

## Flagged records by owner

### Gus Hale (2 of 4 records flagged)
| Record | Failed checks |
|---|---|
| Delta | D: unreadable number Amount "12%"; E: Lifecycle Stage "Prospect" not on list |
| Gamma | D: unreadable number Amount "TBD" |

### Hana Ito (2 of 4 records flagged)
| Record | Failed checks |
|---|---|
| Echo | E: Lifecycle Stage "lead" not on list |
| Hotel | C: unreadable date Create Date "Q1 2026"; D: unreadable number Amount "1e3" |

## Rows that need a look
None.
