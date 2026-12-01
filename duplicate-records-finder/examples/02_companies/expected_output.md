# Duplicate Records Report

**Summary**
- Rows in file: 8
- Records in duplicate groups: 6
- Duplicate groups: 3
- Rows that need a look: 0

**Flags by check**
| Check | Records matched |
|---|---|
| A. Same email | Skipped: no email column set |
| B. Same phone | 4 |
| C. Same name and company | Skipped: no name and company columns set |
| D. Same domain | 4 |
| E. Same company name | 4 |

## Duplicate groups

### Group 1: 2 records, matched on phone, domain, company name
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 2 | Acme Inc | Gus Hale | phone, domain, company name |
| 3 | ACME, Inc. | Gus Hale | phone, domain, company name |

### Group 2: 2 records, matched on domain, company name
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 4 | Bolt LLC | Hana Ito | domain, company name |
| 5 | Bolt Company | Hana Ito | domain, company name |

### Group 3: 2 records, matched on phone
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 8 | Delta Corp | (No owner) | phone |
| 9 | Echo Co | Gus Hale | phone |

## Records in duplicate groups by owner
| Owner | Records |
|---|---|
| Gus Hale | 3 |
| Hana Ito | 2 |
| (No owner) | 1 |

## Rows that need a look
None.
