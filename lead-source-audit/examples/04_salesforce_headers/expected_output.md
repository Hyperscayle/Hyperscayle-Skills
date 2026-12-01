# Lead Source Report

**Summary**
- Rows in file: 6
- Distinct source values: 4
- Records flagged: 3
- Rows that need a look: 0

**Flags by check**
| Check | Records flagged |
|---|---|
| A. No source | 1 |
| B. Placeholder source | 1 |
| C. Not on the allowed list | Skipped: no allowed_sources list set |
| D. Inconsistent spelling | 1 |
| E. No detail source | Skipped: no detail source column set |

## Source values found
| Source value | Records | Notes |
|---|---|---|
| Web | 2 | OK |
| None | 1 | Placeholder |
| Phone Inquiry | 1 | OK |
| web | 1 | Variant of Web |
| (blank) | 1 | No source |

## Flagged records by owner

### Dana Cole (1 of 3 records flagged)
| Record | Source | Failed checks |
|---|---|---|
| Cam Test | web | D: "web" should read "Web" |

### Eli Park (2 of 3 records flagged)
| Record | Source | Failed checks |
|---|---|---|
| Eve Test | (blank) | A: no source |
| Fox Test | None | B: placeholder source "None" |

## Rows that need a look
None.
