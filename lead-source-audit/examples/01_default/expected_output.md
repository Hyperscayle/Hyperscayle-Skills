# Lead Source Report

**Summary**
- Rows in file: 15
- Distinct source values: 9
- Records flagged: 5
- Rows that need a look: 2

**Flags by check**
| Check | Records flagged |
|---|---|
| A. No source | 1 |
| B. Placeholder source | 2 |
| C. Not on the allowed list | Skipped: no allowed_sources list set |
| D. Inconsistent spelling | 2 |
| E. No detail source | Skipped: no Source Detail column in this file |

## Source values found
| Source value | Records | Notes |
|---|---|---|
| Referral | 3 | OK |
| Webinar | 3 | OK |
| Paid Search | 2 | OK |
| other | 1 | Placeholder |
| paid search | 1 | Variant of Paid Search |
| Paid-Search | 1 | Variant of Paid Search |
| Trade Show | 1 | Spelling tie |
| Tradeshow | 1 | Spelling tie |
| Unknown | 1 | Placeholder |
| (blank) | 1 | No source |

## Flagged records by owner

### Dana Cole (2 of 5 records flagged)
| Record | Source | Failed checks |
|---|---|---|
| Cedar | paid search | D: "paid search" should read "Paid Search" |
| Nova | Paid-Search | D: "Paid-Search" should read "Paid Search" |

### Eli Park (2 of 5 records flagged)
| Record | Source | Failed checks |
|---|---|---|
| Haven | (blank) | A: no source |
| Iris | Unknown | B: placeholder source "Unknown" |

### Fay Reed (1 of 4 records flagged)
| Record | Source | Failed checks |
|---|---|---|
| Jade | other | B: placeholder source "other" |

All clear: (No owner) (1 record)

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 8 | Flint | Eli Park | Lead Source | Trade Show | Spelling tie: the most common spellings appear equally often. Pick one. |
| 9 | Grove | Eli Park | Lead Source | Tradeshow | Spelling tie: the most common spellings appear equally often. Pick one. |
