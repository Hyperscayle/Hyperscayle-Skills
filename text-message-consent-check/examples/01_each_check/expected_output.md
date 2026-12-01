# Text Message Consent Report

**Summary**
- Rows in file: 12
- Rows checked: 11
- Rows flagged: 6
- Rows not checked: 1
- Rows that need a look: 0
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Phone but no consent status | 1 |
| B. Consented with no date | 1 |
| C. Opted out but still consented | 2 |
| D. Old consent | 2 |
| E. Status not recognised | 1 |

## Flagged rows
| Row | Contact | Phone | Consent status | Failed checks |
|---|---|---|---|---|
| 2 | maya.c@example.com | 555-0101 | (none) | A: phone on file, no consent status |
| 3 | sam.r@example.com | 555-0102 | Opted in | B: marked consented, no consent date |
| 4 | jo.p@example.com | 555-0103 | Opted in | C: opt-out dated 2026-08-16 but status is still consented (Opted in) |
| 5 | lee.c@example.com | 555-0104 | Opted in | D: consent is 800 days old (limit 730) |
| 6 | ana.r@example.com | 555-0105 | Maybe | E: status not recognised (Maybe) |
| 8 | tom.w@example.com | 555-0107 | Opted in | C: opt-out dated 2026-10-25 but status is still consented (Opted in); D: consent is 900 days old (limit 730) |

## Rows not checked
| Row | Why |
|---|---|
| 12 | No contact |

## Rows that need a look
None.
