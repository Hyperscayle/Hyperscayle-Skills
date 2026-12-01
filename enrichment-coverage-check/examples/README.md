# Examples

Each folder holds an `input.csv` and an `expected_output.md`. These are the regression tests. Rerun
all of them after any edit to `SKILL.md`.

The expected files cover the report only. They leave out the closing sentences and the "What the full
version does" section. All examples use `as_of_date: 2026-11-24`, so set that in CONFIG before running.

| Folder | Config | What it tests |
|---|---|---|
| `01_each_check` | Default | Every check firing at least once, plus rows that pass. A blank record row, an unreadable date and a future date |
| `02_edge_cases` | Default | The 180 and 179 day boundary for D. Padded values and dates. `Unknown Soldier` and `none of the above` passing. `N/A`, `NA`, `-`, `?`, `null`, `None` as placeholders. Whitespace-only values and dates. `2026-02-30`, `11/24/2026` and a future date. 365 and 0 day ages. Two blank record rows. Country at exactly 80% (Pass) and Industry at 73% (Flag, rounded down) |
| `03_hubspot` | `platform: hubspot_contacts` | The HubSpot contacts preset and its headers |
| `04_salesforce` | `platform: salesforce_contacts` | The Salesforce contacts preset and its headers |
| `05_columns_not_set` | Default, with `last_enriched` blank | Checks D and E skipped, shown as `Skipped` in the table and named in the summary |
| `06_clean_list` | Default | A clean list, giving `No flagged records.` and `None.` |
| `sample_data_expected_output.md` | Default | The report for `../sample_data.csv` (30 rows, 23 flagged) |

For 05, set only `last_enriched` to blank before running it.

The two preset examples need `platform` set. The headers in those presets are unverified, so a live
export may need them renamed. The company, Marketo and Pardot presets have no example of their own.
