# Owner Handle Match Report

**Summary**
- Owners in file: 8
- Matched owners: 3
- Owners without a handle: 3
- Owners with more than one handle: 0
- Owners not checked: 2
- Handle rows in file: 8
- Handle rows left out, blank: 2
- Rows that need a look: 2

**Flags by check**
| Check | Items flagged |
|---|---|
| A. Owner without a handle | 3 |
| B. Handle without an owner | 1 |
| C. Email with more than one handle | 0 |
| D. Handle used by more than one email | 0 |

## Owners without a handle
| Row | Owner | Email |
|---|---|---|
| 4 | (No name, row 4) | nobody@example.com |
| 7 | Hal Ray | hal.ray@example.com |
| 8 | Hal Ray | hal.ray@example.com |

## Handles without an owner
| Row | Handle | Email |
|---|---|---|
| 9 | @jon | jon.bell@example.com |

## Emails with more than one handle
None.

## Handles used by more than one email
None.

## Matched owners
| Owner | Email | Handle | Also flagged |
|---|---|---|---|
| Ava Stone | AVA.STONE@example.com | @Ava | None |
| Ivy Cole | ivy.cole@example.com | @ivy | None |
| Moss, Eli | eli.moss@example.com | @eli | None |

## Owners not checked
| Row | Owner | Why |
|---|---|---|
| 5 | Fay Hart | No email |
| 6 | Gina Fox | Email not readable |

## Rows that need a look
| File | Row | Field | Value | What happened |
|---|---|---|---|---|
| Handles | 8 | Email | ivy.cole | Not a readable email. Row not used. |
| Owners | 6 | Owner Email | gina.fox@@example.com | Not a readable email. Owner not checked. |
