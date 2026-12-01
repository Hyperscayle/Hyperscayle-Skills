# Segmentation Report

**Summary**
- Records in file: 6
- Records checked: 6
- Records flagged: 2
- Records not checked: 0
- Records that need a look: 1
- Checks skipped: C (no owner column set); D (no owner column set)

**Flags by check**
| Check | Count |
|---|---|
| A. No size | 1 |
| B. Size outside every band | 1 |
| C. No owner | Skipped |
| D. Owner not listed for the band | Skipped |
| E. Band set-up | 1 |

## Band coverage
| Band | Range | Records | Owners listed | Result |
|---|---|---|---|---|
| Small | 1 to 49 | 1 | 2 | Pass |
| Mid | 50 to 249 | 1 | 2 | Pass |
| Large | 250 to 999 | 1 | 1 | Pass |
| Enterprise | 1000 and up | 0 | 1 | Flag |

## Flagged records
| Row | Record | Size | Owner | Failed checks |
|---|---|---|---|---|
| 4 | A-6003 | 0 | (not set) | B: size 0 is outside every band |
| 5 | A-6004 | (blank) | (not set) | A: no size |

## Rows not checked
None.

## Rows that need a look
| Row | Record | Field | Value | What happened |
|---|---|---|---|---|
| 6 | A-6005 | Employees | about 50 | Could not read this size. Check B skipped. |
