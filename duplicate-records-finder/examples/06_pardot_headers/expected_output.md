# Duplicate Records Report

**Summary**
- Rows in file: 6
- Records in duplicate groups: 3
- Duplicate groups: 1
- Rows that need a look: 0

**Flags by check**
| Check | Records matched |
|---|---|
| A. Same email | 2 |
| B. Same phone | 2 |
| C. Same name and company | Skipped: no name and company columns set |
| D. Same domain | Skipped: no domain column set |
| E. Same company name | Skipped: no company name column set |

## Duplicate groups

### Group 1: 3 records, matched on email, phone
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 2 | g@example.test | Fay Reed | email, phone |
| 3 | h@example.test | Fay Reed | phone |
| 5 | G@example.test | Gus Hale | email |

## Records in duplicate groups by owner
| Owner | Records |
|---|---|
| Fay Reed | 2 |
| Gus Hale | 1 |

## Rows that need a look
None.
