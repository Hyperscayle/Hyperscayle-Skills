# Owner Handle Match Report

**Summary**
- Owners in file: 30
- Matched owners: 24
- Owners without a handle: 3
- Owners with more than one handle: 1
- Owners not checked: 2
- Handle rows in file: 30
- Handle rows left out, blank: 1
- Rows that need a look: 2

**Flags by check**
| Check | Items flagged |
|---|---|
| A. Owner without a handle | 3 |
| B. Handle without an owner | 2 |
| C. Email with more than one handle | 1 |
| D. Handle used by more than one email | 1 |

## Owners without a handle
| Row | Owner | Email |
|---|---|---|
| 29 | (No name, row 29) | anon.owner@example.com |
| 25 | Xena Rowe | xena.rowe@example.com |
| 26 | Yael Nash | yael.nash@example.com |

## Handles without an owner
| Row | Handle | Email |
|---|---|---|
| 29 | @old | old.hire@example.com |
| 30 | @temp | temp.user@example.com |

## Emails with more than one handle
| Email | Handles | Handle rows |
|---|---|---|
| kai.dunn@example.com | @kai; @kai.d | 12, 13 |

## Handles used by more than one email
| Handle | Emails | Handle rows |
|---|---|---|
| @team-west | milo.frost@example.com; nina.shaw@example.com | 15, 16 |

## Matched owners
| Owner | Email | Handle | Also flagged |
|---|---|---|---|
| Ada Quinn | ada.quinn@example.com | @ada | None |
| Ames, Beth | beth.ames@example.com | @beth | None |
| Bram Hale | bram.hale@example.com | @bram | None |
| Cleo Marsh | cleo.marsh@example.com | @cleo | None |
| Dane Ito | dane.ito@example.com | @dane | None |
| Edie Park | edie.park@example.com | @edie | None |
| Finn Cruz | finn.cruz@example.com | @finn | None |
| Gwen Lowe | gwen.lowe@example.com | @gwen | None |
| Hugo Vance | hugo.vance@example.com | @hugo | None |
| Iris Bloom | iris.bloom@example.com | @iris | None |
| Jude Kerr | jude.kerr@example.com | @jude | None |
| Lena Voss | lena.voss@example.com | @lena | None |
| Milo Frost | milo.frost@example.com | @team-west | D |
| Nina Shaw | nina.shaw@example.com | @team-west | D |
| Otto Banks | otto.banks@example.com | @otto | None |
| Pearl Tate | pearl.tate@example.com | @pearl | None |
| Quincy Webb | quincy.webb@example.com | @quincy | None |
| Rhea Cole | rhea.cole@example.com | @rhea | None |
| Seth Gray | seth.gray@example.com | @seth | None |
| Tara Bell | tara.bell@example.com | @tara | None |
| Uri Lane | uri.lane@example.com | @uri | None |
| Vera Holt | vera.holt@example.com | @vera | None |
| Wade Pike | wade.pike@example.com | @wade | None |
| Zane Ford | zane.ford@example.com | @zane | None |

## Owners not checked
| Row | Owner | Why |
|---|---|---|
| 30 | Cal Dorn | No email |
| 31 | Dot Eng | Email not readable |

## Rows that need a look
| File | Row | Field | Value | What happened |
|---|---|---|---|---|
| Handles | 31 | Email | ron.page | Not a readable email. Row not used. |
| Owners | 31 | Owner Email | dot.eng | Not a readable email. Owner not checked. |
