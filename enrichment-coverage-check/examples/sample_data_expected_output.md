# Enrichment Coverage Report

**Summary**
- Records in file: 30
- Records checked: 29
- Records flagged: 23
- Records not checked: 1
- Records that need a look: 1
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Missing enrichment fields | 17 |
| B. Placeholder values | 5 |
| C. Low field coverage | 2 |
| D. Stale enrichment | 6 |
| E. Never enriched | 3 |

## Field coverage
| Field | Filled in | Of | Coverage | Result |
|---|---|---|---|---|
| Job Title | 25 | 29 | 86% | Pass |
| Phone | 23 | 29 | 79% | Flag |
| Industry | 22 | 29 | 75% | Flag |
| Company Size | 24 | 29 | 82% | Pass |
| Country | 27 | 29 | 93% | Pass |

## Flagged records
| Row | Record | Failed checks |
|---|---|---|
| 5 | S-004 | D: last enriched 224 days ago (limit 180) |
| 6 | S-005 | A: missing Phone |
| 7 | S-006 | A: missing Industry |
| 8 | S-007 | A: missing Job Title |
| 9 | S-008 | A: missing Company Size; D: last enriched 228 days ago (limit 180) |
| 10 | S-009 | B: placeholder in Industry (n/a) |
| 11 | S-010 | A: missing Phone; E: no enrichment date |
| 12 | S-011 | B: placeholder in Company Size (Unknown) |
| 13 | S-012 | A: missing Industry; D: last enriched 232 days ago (limit 180) |
| 14 | S-013 | A: missing Country |
| 15 | S-014 | A: missing Job Title |
| 16 | S-015 | A: missing Phone |
| 17 | S-016 | A: missing Company Size; D: last enriched 236 days ago (limit 180) |
| 19 | S-018 | B: placeholder in Industry (n/a) |
| 21 | S-020 | A: missing Phone; E: no enrichment date |
| 22 | S-021 | A: missing Job Title |
| 23 | S-022 | B: placeholder in Company Size (Unknown) |
| 25 | S-024 | A: missing Industry, Company Size; D: last enriched 244 days ago (limit 180) |
| 26 | S-025 | A: missing Phone |
| 27 | S-026 | A: missing Country |
| 28 | S-027 | B: placeholder in Industry (n/a) |
| 29 | S-028 | A: missing Job Title; D: last enriched 248 days ago (limit 180) |
| 31 | S-030 | A: missing Phone, Industry; E: no enrichment date |

## Rows not checked
| Row | Why |
|---|---|
| 18 | No record value |

## Rows that need a look
| Row | Record | Field | Value | What happened |
|---|---|---|---|---|
| 22 | S-021 | Last Enriched | Q3 2026 | Could not read this date. Checks D and E skipped. |
