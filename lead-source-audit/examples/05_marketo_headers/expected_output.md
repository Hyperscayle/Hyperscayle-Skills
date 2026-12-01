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
| Webinar | 2 | OK |
| Content Syndication | 1 | OK |
| TBD | 1 | Placeholder |
| WEBINAR | 1 | Variant of Webinar |
| (blank) | 1 | No source |

## Flagged records by owner

### Dana Cole (1 of 3 records flagged)
| Record | Source | Failed checks |
|---|---|---|
| c@example.test | WEBINAR | D: "WEBINAR" should read "Webinar" |

### Eli Park (3 of 3 records flagged)
| Record | Source | Failed checks |
|---|---|---|
| d@example.test | Content Syndication | E: no detail for Content Syndication |
| e@example.test | TBD | B: placeholder source "TBD" |
| f@example.test | (blank) | A: no source |

## Rows that need a look
None.
