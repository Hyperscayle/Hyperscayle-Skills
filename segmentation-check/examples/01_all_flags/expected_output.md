# Segmentation Report

**Summary**
- Records in file: 10
- Records checked: 9
- Records flagged: 5
- Records not checked: 1
- Records that need a look: 1
- Checks skipped: None

**Flags by check**
| Check | Count |
|---|---|
| A. No size | 2 |
| B. Size outside every band | 1 |
| C. No owner | 2 |
| D. Owner not listed for the band | 1 |
| E. Band set-up | 1 |

## Band coverage
| Band | Range | Records | Owners listed | Result |
|---|---|---|---|---|
| Small | 1 to 49 | 1 | 2 | Pass |
| Mid | 50 to 249 | 2 | 2 | Pass |
| Large | 250 to 999 | 2 | 1 | Pass |
| Enterprise | 1000 and up | 0 | 1 | Flag |

## Flagged records
| Row | Record | Size | Owner | Failed checks |
|---|---|---|---|---|
| 3 | A-1002 | (blank) | Eli Park | A: no size |
| 4 | A-1003 | 0 | Dana Ortiz | B: size 0 is outside every band |
| 5 | A-1004 | 80 | (blank) | C: no owner |
| 6 | A-1005 | 300 | Priya Nair | D: owner Priya Nair is not listed for Large |
| 7 | A-1006 | (blank) | (blank) | A: no size; C: no owner |

## Rows not checked
| Row | Why |
|---|---|
| 11 | No record value |

## Rows that need a look
| Row | Record | Field | Value | What happened |
|---|---|---|---|---|
| 8 | A-1007 | Employees | about 50 | Could not read this size. Checks B and D skipped. |
