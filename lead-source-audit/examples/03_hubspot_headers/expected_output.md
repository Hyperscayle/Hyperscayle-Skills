# Lead Source Report

**Summary**
- Rows in file: 6
- Distinct source values: 4
- Records flagged: 4
- Rows that need a look: 0

**Flags by check**
| Check | Records flagged |
|---|---|
| A. No source | 1 |
| B. Placeholder source | 1 |
| C. Not on the allowed list | Skipped: no allowed_sources list set |
| D. Inconsistent spelling | 1 |
| E. No detail source | 1 |

## Source values found
| Source value | Records | Notes |
|---|---|---|
| Paid Search | 2 | OK |
| Organic Search | 1 | OK |
| Other | 1 | Placeholder |
| paid search | 1 | Variant of Paid Search |
| (blank) | 1 | No source |

## Flagged records by owner

### Dana Cole (1 of 3 records flagged)
| Record | Source | Failed checks |
|---|---|---|
| cam@example.test | paid search | D: "paid search" should read "Paid Search" |

### Eli Park (3 of 3 records flagged)
| Record | Source | Failed checks |
|---|---|---|
| dee@example.test | Organic Search | E: no detail for Organic Search |
| eve@example.test | (blank) | A: no source |
| fay@example.test | Other | B: placeholder source "Other" |

## Rows that need a look
None.
