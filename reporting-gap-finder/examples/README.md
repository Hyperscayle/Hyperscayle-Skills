# Examples

Each folder holds an `input.csv` and an `expected_output.md`. These are the regression tests. Rerun
all of them after any edit to `SKILL.md`.

The expected files cover the report only. They leave out the closing sentences and the "What the full
version does" section.

| Folder | Config | What it tests |
|---|---|---|
| `01_each_check` | Default | Every check firing at least once, plus rows that pass, and a topic with no report |
| `02_unreadable_and_blank` | Default | Blank values flagged, unreadable and future dates in "Rows that need a look", empty rows not checked |
| `03_hubspot_inventory` | `platform: hubspot` | The HubSpot preset: its headers, with checks B and C skipped because that export has no last run or description column |
| `04_salesforce_inventory` | `platform: salesforce` | The Salesforce preset: its headers, with check E skipped because that export has no dashboard column |
| `05_columns_not_set` | Default, with `owner`, `last_run`, `description` and `dashboard` blank and `required_topics: {}` | Skipped checks A, B, C, E and F, shown as `Skipped` in the table and named in the summary. Check D still runs, and a row with a blank name is not checked |
| `sample_data_expected_output.md` | Default | The report for `../sample_data.csv` (31 rows, 9 flagged) |

For 05, the input has only a name column and a notes column, so set those CONFIG entries to blank
before running it.

The two preset examples need `platform` set. The headers in those presets are unverified, so a live
export may need them renamed.
