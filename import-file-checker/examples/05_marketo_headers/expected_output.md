# Import File Report

**Summary**
- Rows in file: 6
- Records flagged: 4
- Records with no flags: 2
- Rows that need a look: 0

**Flags by check**
| Check | Records flagged |
|---|---|
| A. Blank required field | 1 |
| B. Duplicate key | 2 |
| C. Unreadable date | 1 |
| D. Unreadable number | Skipped: no number_fields set |
| E. Value not on list | Skipped: no allowed_values set |

**Problems by field**
| Field | Records affected | Checks |
|---|---|---|
| Email Address | 2 | B |
| Created At | 1 | C |
| Lead Owner | 1 | A |

## Flagged records by owner

### Dana Cole (3 of 3 records flagged)
| Record | Failed checks |
|---|---|
| a@example.test | B: "a@example.test" also in row 3 |
| a@example.test | B: "a@example.test" also in row 2 |
| b@example.test | C: unreadable date Created At "Feb 3 2026" |

### (No owner) (1 of 1 record flagged)
| Record | Failed checks |
|---|---|
| d@example.test | A: blank Lead Owner |

All clear: Eli Park (2 records)

## Rows that need a look
None.
