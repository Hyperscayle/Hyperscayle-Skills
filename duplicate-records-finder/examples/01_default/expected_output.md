# Duplicate Records Report

**Summary**
- Rows in file: 10
- Records in duplicate groups: 7
- Duplicate groups: 3
- Rows that need a look: 1

**Flags by check**
| Check | Records matched |
|---|---|
| A. Same email | 3 |
| B. Same phone | 2 |
| C. Same name and company | 2 |
| D. Same domain | Skipped: no domain column set |
| E. Same company name | Skipped: no company name column set |

## Duplicate groups

### Group 1: 3 records, matched on email
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 2 | Ann Lee | Dana Cole | email |
| 3 | Anne Lee | Dana Cole | email |
| 11 | Ann Lee | Eli Park | email |

### Group 2: 2 records, matched on phone
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 4 | Bob Ray | Dana Cole | phone |
| 5 | Robert Ray | Eli Park | phone |

### Group 3: 2 records, matched on name and company
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 6 | Cy Lo | Eli Park | name and company |
| 7 | Cy Lo | Eli Park | name and company |

## Records in duplicate groups by owner
| Owner | Records |
|---|---|
| Eli Park | 4 |
| Dana Cole | 3 |

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 8 | Di Ox | Fay Reed | Phone | 12345 | Too few digits to compare. Check B skipped for this record. |
