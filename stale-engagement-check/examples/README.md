# Examples

Each folder holds an `input.csv` and an `expected_output.md`. These are the regression tests. Rerun
all of them after any edit to `SKILL.md`.

The expected files cover the report only. They leave out the closing sentences and the "What the full
version does" section. All examples use `as_of_date: 2026-11-24`, so set that in CONFIG before running.

| Folder | Config | What it tests |
|---|---|---|
| `01_each_check` | Default | Every check firing at least once, plus rows that pass. A person engaged 89 days ago passes, a new person with no engagement passes, and a blank contact is not checked |
| `02_edge_cases` | Default | The 90 and 89 day boundaries for A and B, a future last engagement date, a future create date, unreadable dates (`soon`, `13/45/2026`, `2026-02-30`, `n/a`), a row with two unusable dates, padded and mixed case values, a status written ` IN  Progress `, a whitespace-only contact not checked, a person created today, and blank status and owner |
| `03_hubspot` | `platform: hubspot` | The HubSpot preset and its headers |
| `04_salesforce` | `platform: salesforce` | The Salesforce preset and its headers, with one unreadable date |
| `05_marketo` | `platform: marketo` | The Marketo preset and its headers, with one blank contact |
| `06_pardot` | `platform: pardot` | The Pardot preset and its headers, with one unreadable date |
| `07_columns_not_set` | Default, with `created`, `owner` and `status` blank | Checks B to E skipped, shown as `Skipped` in the table and named in the summary. Check A still runs on the last engagement date alone, and unusable dates and a blank contact are still handled |
| `08_clean_list` | Default | A clean list, giving `No flagged rows.` and `None.` |
| `sample_data_expected_output.md` | Default | The report for `../sample_data.csv` (30 rows, 18 flagged) |

For 07, the input has only an email column, a last engagement date column and a notes column, so set
`created`, `owner` and `status` to blank before running it.

The four preset examples need `platform` set. The headers in those presets are unverified, so a live
export may need them renamed.
