# Sync Compare Report

**Summary**
- Rows in Marketo: 5
- Rows in Pardot: 6
- Keys in both systems: 5
- Keys flagged: 4
- Keys that match cleanly: 1
- Rows that need a look: 0

**Flags by check**
| Check | Keys flagged |
|---|---|
| A. In one system only | 0 |
| B. Values differ | 1 |
| C. Same value, written differently | 2 |
| D. Key repeated within a system | 1 |
| E. Filled in one system, blank in the other | 0 |

**Problems by field**
| Field | Keys affected | Checks |
|---|---|---|
| Created | 2 | B, C |
| Company | 1 | C |

## Flagged keys by owner

### Dana Cole (2 of 2 keys flagged)
| Key | Record | Failed checks |
|---|---|---|
| a@example.test | a@example.test | D: appears 2 times in Pardot (rows 2, 7) |
| b@example.test | b@example.test | C: Company written differently (Marketo "Bolt", Pardot "bolt") |

### Eli Park (2 of 3 keys flagged)
| Key | Record | Failed checks |
|---|---|---|
| c@example.test | c@example.test | C: Created written differently (Marketo "Mar 3, 2026", Pardot "2026-03-03") |
| d@example.test | d@example.test | B: Created differs (Marketo "2026-03-04", Pardot "2026-03-05") |

## Rows that need a look
None.
