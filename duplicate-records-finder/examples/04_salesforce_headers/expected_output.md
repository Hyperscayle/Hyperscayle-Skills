# Duplicate Records Report

**Summary**
- Rows in file: 6
- Records in duplicate groups: 6
- Duplicate groups: 3
- Rows that need a look: 0

**Flags by check**
| Check | Records matched |
|---|---|
| A. Same email | 2 |
| B. Same phone | 2 |
| C. Same name and company | 2 |
| D. Same domain | Skipped: no domain column set |
| E. Same company name | Skipped: no company name column set |

## Duplicate groups

### Group 1: 2 records, matched on name and company
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 2 | Ava Test | Dana Cole | name and company |
| 3 | Ava Test | Dana Cole | name and company |

### Group 2: 2 records, matched on email
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 4 | Ben Test | Eli Park | email |
| 5 | Benjamin Test | Eli Park | email |

### Group 3: 2 records, matched on phone
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 6 | Cam Test | Eli Park | phone |
| 7 | Dee Test | Dana Cole | phone |

## Records in duplicate groups by owner
| Owner | Records |
|---|---|
| Dana Cole | 3 |
| Eli Park | 3 |

## Rows that need a look
None.
