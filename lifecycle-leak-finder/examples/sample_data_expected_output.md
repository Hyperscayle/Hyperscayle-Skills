# Lifecycle Leak Report

As of 2026-11-24

**Summary**
- Rows in file: 42
- Closed records skipped: 3
- Open records reviewed: 37
- Records flagged: 18
- Rows that need a look: 4

**Flags by check**
| Check | Records flagged |
|---|---|
| A. Stuck in stage 30+ days | 13 |
| B. Missing entry date | 2 |
| C. Skipped stage | 2 |
| D. Dates out of order | 1 |
| E. Moved backwards | 3 |

## Flagged records by owner

### Dana Cole (4 of 7 open records flagged)
| Record | Stage | Failed checks |
|---|---|---|
| Birch Logistics | Lead | A: 73 days in Lead |
| Dune Analytics | Sales Qualified | A: 67 days in Sales Qualified |
| Garnet Legal | Lead | A: 54 days in Lead; E: now Lead, reached Marketing Qualified |
| Harbor Clinics | Marketing Qualified | B: no entry date for Marketing Qualified |

### Eli Park (4 of 7 open records flagged)
| Record | Stage | Failed checks |
|---|---|---|
| Keystone Rentals | Sales Qualified | C: skipped Marketing Qualified |
| Lumen Optics | Opportunity | D: Sales Qualified dated before Marketing Qualified |
| Nimbus Cloud | Sales Qualified | A: 71 days in Sales Qualified |
| Pine Ridge Schools | Lead | A: 155 days in Lead |

### Fay Reed (2 of 7 open records flagged)
| Record | Stage | Failed checks |
|---|---|---|
| Umbra Labs | Lead | A: 83 days in Lead; E: now Lead, reached Marketing Qualified |
| Willow Freight | Marketing Qualified | B: no entry date for Marketing Qualified |

### Gus Hale (4 of 7 open records flagged)
| Record | Stage | Failed checks |
|---|---|---|
| Anchor Hotels | Opportunity | A: 70 days in Opportunity |
| Elm Street Bakery | Opportunity | C: skipped Sales Qualified |
| Yarrow Studios | Lead | A: 43 days in Lead |
| Zephyr Aero | Marketing Qualified | A: 54 days in Marketing Qualified |

### Hana Ito (3 of 7 open records flagged)
| Record | Stage | Failed checks |
|---|---|---|
| Granite Builders | Lead | A: 67 days in Lead |
| Jade Wellness | Marketing Qualified | A: 46 days in Marketing Qualified |
| Larch Timber | Lead | A: 111 days in Lead; E: now Lead, reached Sales Qualified |

### (No owner) (1 of 2 open records flagged)
| Record | Stage | Failed checks |
|---|---|---|
| Mosaic Media | Lead | A: 86 days in Lead |

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 16 | Onyx Aviation | Eli Park | Date Entered Lead | TBD | Could not read this date. Treated as unknown. |
| 29 | Bluebird Pet Care | Gus Hale | Date Entered Lead | Sept 30 2026 | Could not read this date. Treated as unknown. |
| 31 | Drift Surf Co | Gus Hale | Lifecycle Stage | Subscriber | This stage is not in your stage list or closed list. No checks run. |
| 43 | Opal Mining | Hana Ito | Lifecycle Stage | (blank) | Could not tell which stage this record is in. No checks run. |
