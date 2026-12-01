# Send List Report

**Summary**
- Rows in file: 30
- Rows checked: 29
- Rows flagged: 14
- Rows not checked: 1
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. Invalid email format | 2 |
| B. Duplicate | 4 |
| C. Role address | 3 |
| D. Suppressed | 5 |
| E. No first name | 4 |

## Flagged rows
| Row | Email | First name | Status | Failed checks |
|---|---|---|---|---|
| 3 | ben.lowry@brightpath.io | Ben | Subscribed | B: duplicate of row 31 |
| 4 | info@harborlogistics.com | (none) | Subscribed | C: role address (info); E: no first name |
| 6 | dev.patel@northgate.co | Dev | Unsubscribed | D: suppressed status (Unsubscribed) |
| 9 | grace.kim@vertex.net | Grace | Subscribed | B: duplicate of row 10 |
| 10 | Grace.Kim@vertex.net | Grace | Subscribed | B: duplicate of row 9 |
| 11 | hiro.tanaka@lumen.ai | Hiro | Hard Bounce | D: suppressed status (Hard Bounce) |
| 13 | jon.weber@lumen | Jon | Subscribed | A: invalid email format |
| 14 | sales@pinecrest.com | (none) | Subscribed | C: role address (sales); E: no first name |
| 16 | liam.byrne@pinecrest.com | Liam | Opted Out | D: suppressed status (Opted Out) |
| 18 | noor.ali@orbitworks.com | (none) | Subscribed | E: no first name |
| 20 | priya.nair@cedarhq.com | Priya | Spam Complaint | D: suppressed status (Spam Complaint) |
| 23 | sean.pike@cedarhq.com; sean@cedarhq.com | Sean | Subscribed | A: invalid email format |
| 26 | hello@fieldstone.org | (none) | Unsubscribed | C: role address (hello); D: suppressed status (Unsubscribed); E: no first name |
| 31 | ben.lowry@brightpath.io | Ben | Subscribed | B: duplicate of row 3 |

## Rows not checked
| Row | Why |
|---|---|
| 24 | No email |
