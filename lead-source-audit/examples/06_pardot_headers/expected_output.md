# Lead Source Report

**Summary**
- Rows in file: 6
- Distinct source values: 5
- Records flagged: 1
- Rows that need a look: 2

**Flags by check**
| Check | Records flagged |
|---|---|
| A. No source | 0 |
| B. Placeholder source | 0 |
| C. Not on the allowed list | Skipped: no allowed_sources list set |
| D. Inconsistent spelling | 1 |
| E. No detail source | Skipped: no detail source column set |

## Source values found
| Source value | Records | Notes |
|---|---|---|
| Email Campaign | 2 | OK |
| Email-Campaign | 1 | Variant of Email Campaign |
| Referral | 1 | OK |
| Trade Show | 1 | Spelling tie |
| tradeshow | 1 | Spelling tie |

## Flagged records by owner

### Fay Reed (1 of 3 records flagged)
| Record | Source | Failed checks |
|---|---|---|
| i@example.test | Email-Campaign | D: "Email-Campaign" should read "Email Campaign" |

All clear: Gus Hale (3 records)

## Rows that need a look
| Row | Record | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 6 | k@example.test | Gus Hale | Source | Trade Show | Spelling tie: the most common spellings appear equally often. Pick one. |
| 7 | l@example.test | Gus Hale | Source | tradeshow | Spelling tie: the most common spellings appear equally often. Pick one. |
