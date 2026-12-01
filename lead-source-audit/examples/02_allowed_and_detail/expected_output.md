# Lead Source Report

**Summary**
- Rows in file: 10
- Distinct source values: 9
- Records flagged: 8
- Rows that need a look: 0

**Flags by check**
| Check | Records flagged |
|---|---|
| A. No source | 1 |
| B. Placeholder source | 1 |
| C. Not on the allowed list | 2 |
| D. Inconsistent spelling | 2 |
| E. No detail source | 2 |

## Source values found
| Source value | Records | Notes |
|---|---|---|
| Event | 1 | OK |
| event | 1 | Variant of Event |
| N/A | 1 | Placeholder |
| Organic Search | 1 | OK |
| Paid Search | 1 | OK |
| paid search | 1 | Variant of Paid Search |
| Referal | 1 | Not on allowed list |
| Referral | 1 | OK |
| Webinar | 1 | Not on allowed list |
| (blank) | 1 | No source |

## Flagged records by owner

### Gus Hale (3 of 4 records flagged)
| Record | Source | Failed checks |
|---|---|---|
| Beta | paid search | D: "paid search" should read "Paid Search" |
| Delta | Webinar | C: source not on list "Webinar" |
| Gamma | Organic Search | E: no detail for Organic Search |

### Hana Ito (5 of 6 records flagged)
| Record | Source | Failed checks |
|---|---|---|
| Foxtrot | event | D: "event" should read "Event" |
| Golf | (blank) | A: no source |
| Hotel | N/A | B: placeholder source "N/A" |
| India | Referral | E: no detail for Referral |
| Juliet | Referal | C: source not on list "Referal" |

## Rows that need a look
None.
