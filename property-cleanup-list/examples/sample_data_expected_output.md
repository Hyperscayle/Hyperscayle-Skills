# Property Cleanup Report

**Summary**
- Rows in file: 30
- Rows checked: 29
- Rows flagged: 15
- Rows not checked: 1
- Rows that need a look: 3
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Unused | 4 |
| B. Near-duplicate name | 6 |
| C. No description | 5 |
| D. Temporary-looking name | 5 |
| E. Not edited for a long time | 6 |

## Flagged rows
| Row | Property | Records with value | Failed checks |
|---|---|---|---|
| 4 | job_title | 7100 | B: near-duplicate of row 5 (Job Title) |
| 5 | Job Title | 2300 | B: near-duplicate of row 4 (job_title) |
| 7 | industry_old | 0 | A: no records use this property; C: no description; D: temporary-looking name (old); E: last edited 800 days ago (limit 365) |
| 10 | test_field | 4 | C: no description; D: temporary-looking name (test) |
| 12 | renewal_notes | 450 | C: no description |
| 13 | fax | 12 | E: last edited 1100 days ago (limit 365) |
| 15 | lead_source | 8800 | B: near-duplicate of row 16 (Lead Source) |
| 16 | Lead Source | 1500 | B: near-duplicate of row 15 (lead_source) |
| 17 | lead_source_copy | 0 | A: no records use this property; C: no description; D: temporary-looking name (copy) |
| 19 | webinar_attended | 75 | E: last edited 380 days ago (limit 365) |
| 20 | tmp_import_flag | 0 | A: no records use this property; D: temporary-looking name (tmp); E: last edited 700 days ago (limit 365) |
| 23 | favorite_color | 0 | A: no records use this property; C: no description; E: last edited 900 days ago (limit 365) |
| 26 | timezone | 2900 | B: near-duplicate of row 27 (time_zone) |
| 27 | time_zone | 1100 | B: near-duplicate of row 26 (timezone) |
| 28 | notes_legacy | 300 | D: temporary-looking name (legacy); E: last edited 365 days ago (limit 365) |

## Rows not checked
| Row | Why |
|---|---|
| 22 | No property name |

## Rows that need a look
| Row | Property | Field | Value | What happened |
|---|---|---|---|---|
| 25 | employee_range | Last Edited | abc | Could not read this date. Check E skipped. |
| 29 | trial_start | Records With Value | -5 | Could not read this number. Check A skipped. |
| 30 | trial_end | Last Edited | 2026-11-26 | Date is after the as of date. Check E skipped. |
