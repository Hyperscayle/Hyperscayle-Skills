# Sync Compare Report

**Summary**
- Rows in HubSpot: 5
- Rows in Salesforce: 5
- Keys in both systems: 4
- Keys flagged: 6
- Keys that match cleanly: 0
- Rows that need a look: 0

**Flags by check**
| Check | Keys flagged |
|---|---|
| A. In one system only | 2 |
| B. Values differ | 2 |
| C. Same value, written differently | 1 |
| D. Key repeated within a system | 0 |
| E. Filled in one system, blank in the other | 1 |

**Problems by field**
| Field | Keys affected | Checks |
|---|---|---|
| Phone | 2 | C, E |
| Company | 1 | B |
| Owner | 1 | B |

## Flagged keys by owner

### Dana Cole (2 of 2 keys flagged)
| Key | Record | Failed checks |
|---|---|---|
| a@example.test | a@example.test | C: Phone written differently (HubSpot "555-010-1000", Salesforce "(555) 010-1000") |
| b@example.test | b@example.test | B: Owner differs (HubSpot "Dana Cole", Salesforce "Eli Park") |

### Eli Park (3 of 3 keys flagged)
| Key | Record | Failed checks |
|---|---|---|
| c@example.test | c@example.test | B: Company differs (HubSpot "Cedar", Salesforce "Cedar Inc") |
| d@example.test | d@example.test | E: Phone filled in Salesforce, blank in HubSpot |
| e@example.test | e@example.test | A: only in HubSpot |

### Fay Reed (1 of 1 key flagged)
| Key | Record | Failed checks |
|---|---|---|
| f@example.test | f@example.test | A: only in Salesforce |

## Rows that need a look
None.
