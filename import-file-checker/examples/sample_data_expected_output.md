# Import File Report

**Summary**
- Rows in file: 41
- Records flagged: 16
- Records with no flags: 25
- Rows that need a look: 2

**Flags by check**
| Check | Records flagged |
|---|---|
| A. Blank required field | 3 |
| B. Duplicate key | 4 |
| C. Unreadable date | 3 |
| D. Unreadable number | 4 |
| E. Value not on list | 2 |

**Problems by field**
| Field | Records affected | Checks |
|---|---|---|
| Email | 6 | A, B |
| Amount | 4 | D |
| Create Date | 3 | C |
| Lifecycle Stage | 2 | E |
| Owner | 1 | A |

## Flagged records by owner

### Dana Cole (4 of 8 records flagged)
| Record | Failed checks |
|---|---|
| Cobalt Dental | A: blank Email |
| Dune Analytics | D: unreadable number Amount "TBD" |
| Ember Textiles | E: Lifecycle Stage "Prospect" not on list |
| Fjord Marine | C: unreadable date Create Date "Q1 2026" |

### Eli Park (4 of 8 records flagged)
| Record | Failed checks |
|---|---|
| Keystone Rentals | B: "keystone@example.test" also in row 13 |
| Keystone Rentals North | B: "KEYSTONE@example.test" also in row 12 |
| Nimbus Cloud | C: unreadable date Create Date "31/03/2026" |
| Onyx Aviation | D: unreadable number Amount "45%" |

### Fay Reed (3 of 8 records flagged)
| Record | Failed checks |
|---|---|
| Sable Security | A: blank Email |
| Tidewater Foods | E: Lifecycle Stage "lead" not on list |
| Umbra Labs | C: unreadable date Create Date "May 25 2026" |

### Gus Hale (3 of 8 records flagged)
| Record | Failed checks |
|---|---|
| Anchor Hotels | D: unreadable number Amount "1e4" |
| Bluebird Pet Care | B: "bluebird@example.test" also in row 31 |
| Clover Insurance | B: "bluebird@example.test" also in row 30 |

### Hana Ito (1 of 8 records flagged)
| Record | Failed checks |
|---|---|
| Kite Robotics | D: unreadable number Amount "TBD" |

### (No owner) (1 of 1 record flagged)
| Record | Failed checks |
|---|---|
| Mosaic Media | A: blank Owner |

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 4 | Cobalt Dental | Dana Cole | Email | (blank) | Key is blank. Duplicate check skipped for this record. |
| 21 | Sable Security | Fay Reed | Email | (blank) | Key is blank. Duplicate check skipped for this record. |
