# Routing and Speed Report

As of 2026-11-24

**Summary**
- Rows in file: 42
- Closed records skipped: 2
- Open records reviewed: 40
- Records flagged: 24
- Rows that need a look: 3

**Flags by check**
| Check | Records flagged |
|---|---|
| A. No owner (more than 1 day old) | 1 |
| B. Slow to assign (more than 1 day) | 10 |
| C. No first touch (more than 2 days old) | 7 |
| D. Slow first touch (more than 2 days) | 9 |
| E. Bounced between owners (more than 2 changes) | 5 |

## Flagged records by owner

### Dana Cole (6 of 8 open records flagged)
| Record | Status | Failed checks |
|---|---|---|
| Alma Archer | New | C: no first touch after 5 days |
| Faye Archer | Open | B: assigned after 4 days |
| Fitz Frost | Attempted to Contact | B: assigned after 2 days |
| Kira Archer | New | C: no first touch after 13 days |
| Pike Frost | Working | C: no first touch after 27 days |
| Vera Archer | Working | D: first touch after 4 days |

### Eli Park (5 of 8 open records flagged)
| Record | Status | Failed checks |
|---|---|---|
| Bram Bishop | New | B: assigned after 2 days |
| Gwen Grant | Open | B: assigned after 3 days |
| Lars Bishop | Working | B: assigned after 5 days; C: no first touch after 14 days |
| Rhea Grant | New | B: assigned after 4 days |
| Wade Bishop | Working | D: first touch after 5 days; E: owner changed 3 times |

### Fay Reed (5 of 8 open records flagged)
| Record | Status | Failed checks |
|---|---|---|
| (No name, row 42) | New | C: no first touch after 12 days; E: owner changed 5 times |
| Cora Hayes | New | D: first touch after 4 days |
| Hugo Hayes | Working | B: assigned after 3 days; D: first touch after 6 days |
| Maya Castro | Working | D: first touch after 4 days; E: owner changed 5 times |
| Xena Castro | Working | D: first touch after 4 days |

### Gus Lane (2 of 8 open records flagged)
| Record | Status | Failed checks |
|---|---|---|
| Dax Dunn | New | D: first touch after 6 days |
| Nico Dunn | New | E: owner changed 3 times |

### Hana Moss (5 of 6 open records flagged)
| Record | Status | Failed checks |
|---|---|---|
| Elio Jarvis | Attempted to Contact | C: no first touch after 4 days |
| Esme Ellis | New | B: assigned after 3 days |
| Jude Jarvis | Open | B: assigned after 2 days; D: first touch after 6 days |
| Opal Ellis | Working | B: assigned after 2 days |
| Uri Jarvis | Open | D: first touch after 7 days; E: owner changed 5 times |

### (No owner) (1 of 2 open records flagged)
| Record | Status | Failed checks |
|---|---|---|
| Quinn Vale | New | A: no owner after 15 days; C: no first touch after 15 days |

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 40 | Una Bell | Dana Cole | Create Date | TBD | Could not read this date. Checks A to D skipped. |
| 41 | Vance Cruz | Eli Park | First Touch Date | Q1 2027 | Could not read this date. Check D skipped. |
| 43 | Wren Dale | Gus Lane | Owner Change Count | x | Could not read this number. Check E skipped. |
