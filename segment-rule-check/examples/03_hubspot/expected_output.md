# Segment Rule Report

**Summary**
- Rows in file: 7
- Rows checked: 7
- Rows flagged: 4
- Rows not checked: 0
- Rows that need a look: 2
- As of date: 2026-11-24
- Checks skipped: B (no rule column set); D (no rule column set)

**Flags by check**
| Check | Count |
|---|---|
| A. No owner | 1 |
| B. No rule | Skipped |
| C. Duplicate segment name | 2 |
| D. Duplicate rule | Skipped |
| E. No members | 1 |
| F. Not edited recently | 2 |

## Flagged rows
| Row | Segment | Owner | Failed checks |
|---|---|---|---|
| 3 | Webinar Attendees | (none) | A: no owner; E: no members |
| 4 | Customer Newsletter | Ben Ortiz | C: same name as row 5; F: last edited 2025-06-15, 527 days ago (limit 365) |
| 5 | customer newsletter | Ben Ortiz | C: same name as row 4 |
| 6 | Event Booth Scans | Cara Lim | F: no edit date logged |

## Rows not checked
None.

## Rows that need a look
| Row | Segment | Field | Value | What happened |
|---|---|---|---|---|
| 7 | Churn Risk Contacts | Size | n/a | Could not read this number. Check E skipped. |
| 8 | Trial Users | Last updated | 2026-12-15 | Date is after the as of date. Check F skipped. |
