# Duplicate Records Report

**Summary**
- Rows in file: 6
- Records in duplicate groups: 2
- Duplicate groups: 1
- Rows that need a look: 1

**Flags by check**
| Check | Records matched |
|---|---|
| A. Same email | 2 |
| B. Same phone | 2 |
| C. Same name and company | Skipped: no name and company columns set |
| D. Same domain | Skipped: no domain column set |
| E. Same company name | Skipped: no company name column set |

## Duplicate groups

### Group 1: 2 records, matched on email, phone
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 2 | a@example.test | Dana Cole | email, phone |
| 3 | a@example.test | Dana Cole | email, phone |

## Records in duplicate groups by owner
| Owner | Records |
|---|---|
| Dana Cole | 2 |

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 5 | c@example.test | Eli Park | Phone Number | 98765 | Too few digits to compare. Check B skipped for this record. |
