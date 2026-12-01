# Import File Report

**Summary**
- Rows in file: 7
- Records flagged: 3
- Records with no flags: 4
- Rows that need a look: 0

**Flags by check**
| Check | Records flagged |
|---|---|
| A. Blank required field | 0 |
| B. Duplicate key | 2 |
| C. Unreadable date | 1 |
| D. Unreadable number | Skipped: no number_fields set |
| E. Value not on list | Skipped: no allowed_values set |

**Problems by field**
| Field | Records affected | Checks |
|---|---|---|
| Email | 2 | B |
| Created At | 1 | C |

## Flagged records by owner

### Fay Reed (1 of 4 records flagged)
| Record | Failed checks |
|---|---|
| J@Example.test | B: "J@Example.test" also in row 5 |

### Gus Hale (2 of 3 records flagged)
| Record | Failed checks |
|---|---|
| j@example.test | B: "j@example.test" also in row 8 |
| k@example.test | C: unreadable date Created At "46300" |

## Rows that need a look
None.
