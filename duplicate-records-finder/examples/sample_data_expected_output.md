# Duplicate Records Report

**Summary**
- Rows in file: 40
- Records in duplicate groups: 12
- Duplicate groups: 6
- Rows that need a look: 1

**Flags by check**
| Check | Records matched |
|---|---|
| A. Same email | 4 |
| B. Same phone | 6 |
| C. Same name and company | 6 |
| D. Same domain | Skipped: no domain column set |
| E. Same company name | Skipped: no company name column set |

## Duplicate groups

### Group 1: 2 records, matched on email
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 2 | Alex Moran | Dana Cole | email |
| 3 | Alexander Moran | Dana Cole | email |

### Group 2: 2 records, matched on phone
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 4 | Beth Quinn | Dana Cole | phone |
| 5 | Bethany Quinn | Eli Park | phone |

### Group 3: 2 records, matched on name and company
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 7 | Dina Cole | Dana Cole | name and company |
| 8 | Dina Cole | Dana Cole | name and company |

### Group 4: 2 records, matched on name and company
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 14 | Jack Reid | Eli Park | name and company |
| 15 | Jack Reid | Eli Park | name and company |

### Group 5: 2 records, matched on email, phone, name and company
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 18 | Mia Cruz | Eli Park | email, phone, name and company |
| 19 | Mia Cruz | Fay Reed | email, phone, name and company |

### Group 6: 2 records, matched on phone
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 29 | Wes Kidd | Gus Hale | phone |
| 31 | Yan Pike | Gus Hale | phone |

## Records in duplicate groups by owner
| Owner | Records |
|---|---|
| Dana Cole | 5 |
| Eli Park | 4 |
| Gus Hale | 2 |
| Fay Reed | 1 |

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 20 | Ned Park | Eli Park | Phone | 12345 | Too few digits to compare. Check B skipped for this record. |
