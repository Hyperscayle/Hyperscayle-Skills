# Text Message Consent Report

**Summary**
- Rows in file: 23
- Rows checked: 22
- Rows flagged: 7
- Rows not checked: 1
- Rows that need a look: 8
- As of date: 2026-11-24
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Phone but no consent status | 0 |
| B. Consented with no date | 2 |
| C. Opted out but still consented | 3 |
| D. Old consent | 2 |
| E. Status not recognised | 2 |

## Flagged rows
| Row | Contact | Phone | Consent status | Failed checks |
|---|---|---|---|---|
| 2 | exact730@example.com | 555-0201 | Opted in | D: consent is 730 days old (limit 730) |
| 4 | sameday@example.com | 555-0203 | Opted in | C: opt-out dated 2026-05-08 but status is still consented (Opted in) |
| 6 | blankconsent@example.com | 555-0205 | Opted in | B: marked consented, no consent date; C: opt-out dated 2026-06-27 but status is still consented (Opted in) |
| 9 | badoptout@example.com | 555-0208 | Opted in | D: consent is 800 days old (limit 730) |
| 13 | maybelater@example.com | 555-0212 | Maybe  Later | E: status not recognised (Maybe  Later) |
| 23 | badstatusbaddate@example.com | 555-0222 | Sent | E: status not recognised (Sent) |
| 24 | twofails@example.com | 555-0223 | Yes | B: marked consented, no consent date; C: opt-out dated 2026-11-04 but status is still consented (Yes) |

## Rows not checked
| Row | Why |
|---|---|
| 22 | No contact |

## Rows that need a look
| Row | Contact | Field | Value | What happened |
|---|---|---|---|---|
| 7 | badconsent@example.com | SMS Consent Date | soon | Could not read this date. Checks B, C and D skipped. |
| 8 | futureconsent@example.com | SMS Consent Date | 2026-11-29 | Date is after the as of date. Checks B, C and D skipped. |
| 9 | badoptout@example.com | SMS Opt Out Date | n/a | Could not read this date. Check C skipped. |
| 10 | futureoptout@example.com | SMS Opt Out Date | 2026-11-27 | Date is after the as of date. Check C skipped. |
| 11 | bothbad@example.com | SMS Consent Date | 13/45/2026 | Could not read this date. Checks B, C and D skipped. |
| 11 | bothbad@example.com | SMS Opt Out Date | 2026-02-30 | Could not read this date. Check C skipped. |
| 18 | outbadconsent@example.com | SMS Consent Date | later | Could not read this date. Checks B, C and D skipped. |
| 23 | badstatusbaddate@example.com | SMS Consent Date | soon | Could not read this date. Checks B, C and D skipped. |
