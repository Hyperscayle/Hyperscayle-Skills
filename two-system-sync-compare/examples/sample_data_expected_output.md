# Sync Compare Report

**Summary**
- Rows in System 1: 42
- Rows in System 2: 42
- Keys in both systems: 38
- Keys flagged: 18
- Keys that match cleanly: 25
- Rows that need a look: 1

**Flags by check**
| Check | Keys flagged |
|---|---|
| A. In one system only | 5 |
| B. Values differ | 5 |
| C. Same value, written differently | 4 |
| D. Key repeated within a system | 2 |
| E. Filled in one system, blank in the other | 2 |

**Problems by field**
| Field | Keys affected | Checks |
|---|---|---|
| Phone | 4 | B, C, E |
| Company | 3 | B, C, E |
| Created | 2 | B, C |
| Owner | 2 | B |

## Flagged keys by owner

### Dana Cole (2 of 9 keys flagged)
| Key | Record | Failed checks |
|---|---|---|
| k36@example.test | k36@example.test | D: appears 2 times in System 2 (rows 35, 36) |
| k41@example.test | k41@example.test | A: only in System 1 |

### Eli Park (6 of 9 keys flagged)
| Key | Record | Failed checks |
|---|---|---|
| k02@example.test | k02@example.test | C: Phone written differently (System 1 "555-011-0002", System 2 "(555) 011-0002") |
| k12@example.test | k12@example.test | B: Owner differs (System 1 "Eli Park", System 2 "Fay Reed") |
| k17@example.test | k17@example.test | B: Company differs (System 1 "Company 17", System 2 "Company 17 Inc") |
| k22@example.test | k22@example.test | B: Created differs (System 1 "2026-01-23", System 2 "2026-01-24") |
| k27@example.test | k27@example.test | C: Created written differently (System 1 "2026-01-28", System 2 "1/28/2026") |
| k42@example.test | k42@example.test | A: only in System 2 |

### Fay Reed (3 of 8 keys flagged)
| Key | Record | Failed checks |
|---|---|---|
| k03@example.test | k03@example.test | B: Owner differs (System 1 "Fay Reed", System 2 "Gus Hale") |
| k08@example.test | k08@example.test | B: Phone differs (System 1 "555-011-0008", System 2 "555-011-9999") |
| k33@example.test | k33@example.test | A: only in System 1 |

### Gus Hale (4 of 8 keys flagged)
| Key | Record | Failed checks |
|---|---|---|
| k09@example.test | k09@example.test | C: Company written differently (System 1 "Company 09", System 2 "COMPANY 09") |
| k14@example.test | k14@example.test | C: Phone written differently (System 1 "555-011-0014", System 2 "+1 555 011 0014") |
| k19@example.test | k19@example.test | E: Phone filled in System 1, blank in System 2 |
| k24@example.test | k24@example.test | D: appears 2 times in System 1 (rows 25, 26) |

### Hana Ito (2 of 8 keys flagged)
| Key | Record | Failed checks |
|---|---|---|
| k05@example.test | k05@example.test | A: only in System 1 |
| k30@example.test | k30@example.test | E: Company filled in System 2, blank in System 1 |

### (No owner) (1 of 1 key flagged)
| Key | Record | Failed checks |
|---|---|---|
| k43@example.test | k43@example.test | A: only in System 2 |

## Rows that need a look
| System | Row | Field | Value | What happened |
|---|---|---|---|---|
| System 2 | 43 | Email | (blank) | Key is blank. Not compared. |
