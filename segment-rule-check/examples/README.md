# Examples

Each folder holds an `input.csv` and an `expected_output.md`. These are the regression tests. Rerun
all of them after any edit to `SKILL.md`.

The expected files cover the report only. They leave out the closing sentences and the "What the full
version does" section.

| Folder | Config | What it tests |
|---|---|---|
| `01_each_check` | Default | Every check firing at least once, plus rows that pass |
| `02_unreadable_and_blank` | Default | Blank values, unreadable member counts and dates, future dates, spaced static type, unknown type with no rule, blank-name row not checked |
| `03_hubspot` | `platform: hubspot` | The HubSpot preset: its headers, with checks B and D skipped because that export has no rule column |
| `04_salesforce` | `platform: salesforce` | The Salesforce preset: its headers, with check E skipped (no member count) and no static exemption for check B (no type column) |
| `05_marketo` | `platform: marketo` | The Marketo preset: its headers, with no type column |
| `06_pardot` | `platform: pardot` | The Pardot preset: its headers, including a member count with a thousands comma that goes in "Rows that need a look" |
| `07_columns_not_set` | Default, with `owner`, `segment_type`, `rule`, `members` and `last_edited` blank | Skipped checks A, B, D, E and F, shown as `Skipped` in the table and named in the summary. Check C still runs, and a row with a blank name is not checked |
| `sample_data_expected_output.md` | Default | The report for `../sample_data.csv` (30 rows, 13 flagged) |

For 07, the input has only a name column and a notes column, so set those CONFIG entries to blank
before running it.

The four preset examples need `platform` set. The headers in those presets are unverified, so a live
export may need them renamed.
