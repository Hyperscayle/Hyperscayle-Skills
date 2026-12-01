# Owner Handle Match Report

**Summary**
- Owners in file: 6
- Matched owners: 4
- Owners without a handle: 1
- Owners with more than one handle: 1
- Owners not checked: 0
- Handle rows in file: 7
- Handle rows left out, blank: 0
- Rows that need a look: 0

**Flags by check**
| Check | Items flagged |
|---|---|
| A. Owner without a handle | 1 |
| B. Handle without an owner | 1 |
| C. Email with more than one handle | 1 |
| D. Handle used by more than one email | 1 |

## Owners without a handle
| Row | Owner | Email |
|---|---|---|
| 7 | Fay Hart | fay.hart@example.com |

## Handles without an owner
| Row | Handle | Email |
|---|---|---|
| 8 | @gus | gus.reed@example.com |

## Emails with more than one handle
| Email | Handles | Handle rows |
|---|---|---|
| cara.lin@example.com | @cara; @clin | 4, 5 |

## Handles used by more than one email
| Handle | Emails | Handle rows |
|---|---|---|
| @sharedrep | dev.patel@example.com; eli.moss@example.com | 6, 7 |

## Matched owners
| Owner | Email | Handle | Also flagged |
|---|---|---|---|
| Ava Stone | ava.stone@example.com | @ava | None |
| Ben Ortiz | ben.ortiz@example.com | @ben | None |
| Dev Patel | dev.patel@example.com | @sharedrep | D |
| Eli Moss | eli.moss@example.com | @sharedrep | D |

## Owners not checked
None.

## Rows that need a look
None.
