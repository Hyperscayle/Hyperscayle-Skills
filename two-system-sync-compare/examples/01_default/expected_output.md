# Sync Compare Report

**Summary**
- Rows in System 1: 10
- Rows in System 2: 8
- Keys in both systems: 7
- Keys flagged: 8
- Keys that match cleanly: 1
- Rows that need a look: 1

**Flags by check**
| Check | Keys flagged |
|---|---|
| A. In one system only | 2 |
| B. Values differ | 3 |
| C. Same value, written differently | 1 |
| D. Key repeated within a system | 1 |
| E. Filled in one system, blank in the other | 1 |

**Problems by field**
| Field | Keys affected | Checks |
|---|---|---|
| Phone | 3 | B, C, E |
| Company | 2 | C, E |
| Created | 2 | B, C |
| Owner | 1 | B |

## Flagged keys by owner

### Dana Cole (2 of 2 keys flagged)
| Key | Record | Failed checks |
|---|---|---|
| a@example.test | a@example.test | C: Phone written differently (System 1 "(555) 010-1000", System 2 "+1 555 010 1000"), Company written differently (System 1 "Acme Inc", System 2 "ACME Inc"), Created written differently (System 1 "2026-01-05", System 2 "01/05/2026") |
| b@example.test | b@example.test | B: Owner differs (System 1 "Dana Cole", System 2 "Eli Park") |

### Eli Park (3 of 3 keys flagged)
| Key | Record | Failed checks |
|---|---|---|
| c@example.test | c@example.test | B: Phone differs (System 1 "555-010-3000", System 2 "555-010-3999") |
| d@example.test | d@example.test | B: Created differs (System 1 "2026-01-08", System 2 "2026-01-09") |
| e@example.test | e@example.test | E: Phone filled in System 2, blank in System 1, Company filled in System 1, blank in System 2 |

### Fay Reed (2 of 3 keys flagged)
| Key | Record | Failed checks |
|---|---|---|
| g@example.test | g@example.test | D: appears 2 times in System 1 (rows 8, 9) |
| only1@example.test | only1@example.test | A: only in System 1 |

### Gus Hale (1 of 1 key flagged)
| Key | Record | Failed checks |
|---|---|---|
| only2@example.test | only2@example.test | A: only in System 2 |

## Rows that need a look
| System | Row | Field | Value | What happened |
|---|---|---|---|---|
| System 1 | 11 | Email | (blank) | Key is blank. Not compared. |
