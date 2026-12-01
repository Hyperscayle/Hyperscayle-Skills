# Import File Report

**Summary**
- Rows in file: 10
- Records flagged: 6
- Records with no flags: 4
- Rows that need a look: 1

**Flags by check**
| Check | Records flagged |
|---|---|
| A. Blank required field | 2 |
| B. Duplicate key | 2 |
| C. Unreadable date | 2 |
| D. Unreadable number | Skipped: no number_fields set |
| E. Value not on list | Skipped: no allowed_values set |

**Problems by field**
| Field | Records affected | Checks |
|---|---|---|
| Email | 3 | A, B |
| Create Date | 2 | C |
| Owner | 1 | A |

## Flagged records by owner

### Dana Cole (2 of 3 records flagged)
| Record | Failed checks |
|---|---|
| Bolt | A: blank Email |
| Cedar | C: unreadable date Create Date "TBD" |

### Eli Park (2 of 4 records flagged)
| Record | Failed checks |
|---|---|
| Delta | B: "dup@example.test" also in row 6 |
| Delta Two | B: "DUP@example.test" also in row 5 |

### Fay Reed (1 of 2 records flagged)
| Record | Failed checks |
|---|---|
| Haven | C: unreadable date Create Date "31/12/2026" |

### (No owner) (1 of 1 record flagged)
| Record | Failed checks |
|---|---|
| Grove | A: blank Owner |

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 3 | Bolt | Dana Cole | Email | (blank) | Key is blank. Duplicate check skipped for this record. |
