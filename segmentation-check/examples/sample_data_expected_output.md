# Segmentation Report

**Summary**
- Records in file: 40
- Records checked: 39
- Records flagged: 13
- Records not checked: 1
- Records that need a look: 5
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. No size | 2 |
| B. Size outside every band | 2 |
| C. No owner | 5 |
| D. Owner not listed for the band | 6 |
| E. Band set-up | 1 |

## Band coverage
| Band | Range | Records | Owners listed | Result |
|---|---|---|---|---|
| Small | 1 to 49 | 12 | 2 | Pass |
| Mid | 50 to 249 | 10 | 2 | Pass |
| Large | 250 to 999 | 8 | 1 | Pass |
| Enterprise | 1000 and up | 0 | 1 | Flag |

## Flagged records
| Row | Record | Size | Owner | Failed checks |
|---|---|---|---|---|
| 13 | S-012 | 18 | Priya Nair | D: owner Priya Nair is not listed for Small |
| 14 | S-013 | 75 | Dana Ortiz | D: owner Dana Ortiz is not listed for Mid |
| 15 | S-014 | 500 | Marcus Bell | D: owner Marcus Bell is not listed for Large |
| 16 | S-015 | 25 | (blank) | C: no owner |
| 17 | S-016 | 180 | (blank) | C: no owner |
| 18 | S-017 | (blank) | Dana Ortiz | A: no size |
| 19 | S-018 | (blank) | (blank) | A: no size; C: no owner |
| 20 | S-019 | 0 | Eli Park | B: size 0 is outside every band |
| 21 | S-020 | 0 | (blank) | B: size 0 is outside every band; C: no owner |
| 24 | S-023 | 50-100 | (blank) | C: no owner |
| 28 | S-027 | 15 | Tom Walker | D: owner Tom Walker is not listed for Small |
| 29 | S-028 | 260 | Dana Ortiz | D: owner Dana Ortiz is not listed for Large |
| 36 | S-035 | 310 | Tom Walker | D: owner Tom Walker is not listed for Large |

## Rows not checked
| Row | Why |
|---|---|
| 30 | No record value |

## Rows that need a look
| Row | Record | Field | Value | What happened |
|---|---|---|---|---|
| 22 | S-021 | Employees | about 50 | Could not read this size. Checks B and D skipped. |
| 23 | S-022 | Employees | 1,200 | Could not read this size. Checks B and D skipped. |
| 24 | S-023 | Employees | 50-100 | Could not read this size. Checks B and D skipped. |
| 40 | S-039 | Employees | -3 | Could not read this size. Checks B and D skipped. |
| 41 | S-040 | Employees | 1.5 | Could not read this size. Checks B and D skipped. |
