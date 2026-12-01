# Stale Engagement Report

**Summary**
- Rows in file: 7
- Rows checked: 6
- Rows flagged: 2
- Rows not checked: 1
- Rows that need a look: 2
- As of date: 2026-11-24
- Checks skipped: B (no create date column set); C (no create date column set); D (no owner column set); E (no status column set)

**Flags by check**
| Check | Count |
|---|---|
| A. Gone quiet | 2 |
| B. Never engaged | Skipped |
| C. Dates out of order | Skipped |
| D. Quiet with no owner | Skipped |
| E. Still marked active | Skipped |

## Flagged rows
| Row | Contact | Last engaged | Owner | Failed checks |
|---|---|---|---|---|
| 2 | xan@example.com | 2026-06-27 | (none) | A: last engaged 150 days ago (limit 90) |
| 4 | zed@example.com | 2026-08-26 | (none) | A: last engaged 90 days ago (limit 90) |

## Rows not checked
| Row | Why |
|---|---|
| 8 | No contact |

## Rows that need a look
| Row | Contact | Field | Value | What happened |
|---|---|---|---|---|
| 6 | bea@example.com | Last Engagement Date | later | Could not read this date. Checks A to E skipped. |
| 7 | cy@example.com | Last Engagement Date | 2026-11-26 | Date is after the as of date. Checks A to E skipped. |
