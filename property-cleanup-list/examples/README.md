# Examples

Each folder holds an `input.csv` and an `expected_output.md`. These are the regression tests. Rerun
all of them after any edit to `SKILL.md`.

The expected files cover the report only. They leave out the closing sentences and the "What the full
version does" section. All examples use `as_of_date: 2026-11-24`, so set that in CONFIG before running.

| Folder | Config | What it tests |
|---|---|---|
| `01_each_check` | Default | Every check firing at least once, plus rows that pass. A description that mentions "Old" does not flag the name, and a blank name is not checked |
| `02_edge_cases` | Default | Counts of `0`, `00`, `-1`, `1,200`, `12.5` and blank. The 365 and 364 day boundaries for E. A future date and an unreadable date. A near-duplicate group of three. Names that differ only by case or punctuation. Names with only symbols, which have no key. Whole word matching (`Testimonial` and `Gold Tier` pass, `Test_Score` and `Lead Source Old` flag). Padded values, a whitespace-only description and name, a row with two unusable values, and a property that fails four checks |
| `03_hubspot` | `platform: hubspot` | The HubSpot preset and its headers |
| `04_salesforce` | `platform: salesforce` | The Salesforce preset and its headers |
| `05_columns_not_set` | Default, with `usage_count` and `last_edited` blank | Checks A and E skipped, shown as `Skipped` in the table and named in the summary. The count cell shows `(none)` |
| `06_clean_list` | Default | A clean list, giving `No flagged rows.` and `None.`. A property edited 364 days ago passes |
| `07_no_last_edited_column` | Default, with `last_edited` blank | Check E skipped while A still runs |
| `sample_data_expected_output.md` | Default | The report for `../sample_data.csv` (30 rows, 15 flagged) |

For 05, the input has only a name column and a description column, so set `usage_count` and
`last_edited` to blank before running it. For 07, set only `last_edited` to blank.

The two preset examples need `platform` set. The headers in those presets are unverified, so a live
export may need them renamed.
