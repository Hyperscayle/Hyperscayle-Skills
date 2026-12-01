# Examples

Each folder holds an `input.csv` and an `expected_output.md`. These are the regression tests. Rerun
all of them after any edit to `SKILL.md`.

The expected files cover the report only. They leave out the closing sentences and the "What the full
version does" section.

| Folder | Config | What it tests |
|---|---|---|
| `01_each_check` | Default | Every check firing at least once, plus rows that pass |
| `02_unreadable_and_blank` | Default | Blank values skipped quietly, unreadable values in "Rows that need a look", empty rows not checked |
| `03_hubspot_types` | `platform: hubspot` | The HubSpot preset: its headers, its type names, and a required value that cannot be read (`sometimes`) |
| `04_salesforce_types` | `platform: salesforce` | The Salesforce preset: its headers, its type names, and a type not in the list (`Rich Text`) |
| `05_columns_not_set` | Default, with `target_required`, `source_type`, `target_type`, `source_length` and `target_length` all blank | Skipped checks B, D and E, shown as `Skipped` in the table and named in the summary |
| `sample_data_expected_output.md` | Default | The report for `../sample_data.csv` (32 rows, 10 flagged) |

For 05, the input has only two columns, so set those five CONFIG entries to blank before running it.

The two preset examples need `platform` set. The headers and type names in those presets are
unverified, so a live sheet may need them renamed.
