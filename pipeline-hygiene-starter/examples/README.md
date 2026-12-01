# Test examples

Each folder holds a small `input.csv` and the exact report the skill should produce from it.
Run every example after you edit `SKILL.md`. If the report does not match, the edit changed
behavior.

All examples use the default CONFIG with `as_of_date: "2026-11-24"`. The expected files cover the
report only. They leave out the closing "what to fix first" sentences and the "What the full
version does" section, since those are fixed text or free text.

| Folder | What it tests |
|---|---|
| `01_closed_and_amounts` | Closed deals skipped even when messy, stage with a trailing space, blank vs zero vs `0.00` amounts, `$1,250`, an unreadable amount, a deal missing both amount and close date |
| `02_date_formats` | ISO, slash, two digit year, month names, time of day, unreadable dates (`31/12/2026`, `Q1 2027`, `46300`), blank activity date falling back to create date |
| `03_multi_fail_and_boundaries` | One deal failing all five checks, exactly 14 vs 13 days, close date today vs yesterday, 2 vs 3 changes, blank contacts, lowercase stage, blank owner, blank stage |
| `04_no_change_column` | Check E skipped when the column is missing, plus the "All clear" line |

`sample_deals_expected_output.md` is the expected report for `../sample_deals.csv`, with the same
as of date.
