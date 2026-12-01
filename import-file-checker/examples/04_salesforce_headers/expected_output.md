# Import File Report

**Summary**
- Rows in file: 6
- Records flagged: 4
- Records with no flags: 2
- Rows that need a look: 1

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
| Email | 3 | A, B |
| Created Date | 1 | C |

## Flagged records by owner

### Dana Cole (2 of 3 records flagged)
| Record | Failed checks |
|---|---|
| Ava Test | B: "ava@example.test" also in row 6 |
| Ben Test | A: blank Email |

### Eli Park (2 of 3 records flagged)
| Record | Failed checks |
|---|---|
| Cam Test | C: unreadable date Created Date "2/30/2026" |
| Eve Test | B: "ava@example.test" also in row 2 |

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 3 | Ben Test | Dana Cole | Email | (blank) | Key is blank. Duplicate check skipped for this record. |
