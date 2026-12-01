# Segment Rule Report

**Summary**
- Rows in file: 30
- Rows checked: 29
- Rows flagged: 13
- Rows not checked: 1
- Rows that need a look: 2
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. No owner | 2 |
| B. No rule | 2 |
| C. Duplicate segment name | 2 |
| D. Duplicate rule | 4 |
| E. No members | 2 |
| F. Not edited recently | 5 |

## Flagged rows
| Row | Segment | Owner | Failed checks |
|---|---|---|---|
| 6 | Newsletter Subscribers | Ben Ortiz | D: same rule as row 7 |
| 7 | Newsletter Subs | Ben Ortiz | D: same rule as row 6 |
| 8 | Promo 2023 | Ben Ortiz | E: no members; F: last edited 2024-02-14, 1014 days ago (limit 365) |
| 10 | Hot Leads | Cara Lim | C: same name as row 11 |
| 11 | Hot Leads | Cara Lim | C: same name as row 10 |
| 12 | Enterprise Accounts | Cara Lim | D: same rule as row 13 |
| 13 | Large Companies | Cara Lim | D: same rule as row 12 |
| 16 | Partner Contacts | Dev Shah | F: last edited 2025-02-10, 652 days ago (limit 365) |
| 17 | Unowned Event List | (none) | A: no owner |
| 18 | Imported Leads May | (none) | A: no owner; B: no rule; E: no members; F: last edited 2025-05-20, 553 days ago (limit 365) |
| 20 | Winback Targets | Dev Shah | F: last edited 2025-11-23, 366 days ago (limit 365) |
| 23 | Demo Requests | Eli Park | F: no edit date logged |
| 28 | Cold Accounts | Cara Lim | B: no rule |

## Rows not checked
| Row | Why |
|---|---|
| 30 | No segment name |

## Rows that need a look
| Row | Segment | Field | Value | What happened |
|---|---|---|---|---|
| 24 | Free Tier Users | Member Count | n/a | Could not read this number. Check E skipped. |
| 26 | Closed Lost 2025 | Last Edited | 2026-12-02 | Date is after the as of date. Check F skipped. |
