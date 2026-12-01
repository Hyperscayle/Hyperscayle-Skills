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
| Email | 2 | B |
| Contact owner | 1 | A |
| Create Date | 1 | C |

## Flagged records by owner

### Dana Cole (1 of 2 records flagged)
| Record | Failed checks |
|---|---|
| b@example.test | B: "b@example.test" also in row 4 |

### Eli Park (2 of 3 records flagged)
| Record | Failed checks |
|---|---|
| b@example.test | B: "b@example.test" also in row 3 |
| d@example.test | C: unreadable date Create Date "TBD" |

### (No owner) (1 of 1 record flagged)
| Record | Failed checks |
|---|---|
| c@example.test | A: blank Contact owner |

## Rows that need a look
None.
