# Duplicate Records Report

**Summary**
- Rows in file: 6
- Records in duplicate groups: 4
- Duplicate groups: 2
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

### Group 1: 2 records, matched on email
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 2 | a@example.test | Dana Cole | email |
| 3 | A@example.test | Eli Park | email |

### Group 2: 2 records, matched on phone
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 4 | b@example.test | Dana Cole | phone |
| 5 | c@example.test | Eli Park | phone |

## Records in duplicate groups by owner
| Owner | Records |
|---|---|
| Dana Cole | 2 |
| Eli Park | 2 |

## Rows that need a look
None.
