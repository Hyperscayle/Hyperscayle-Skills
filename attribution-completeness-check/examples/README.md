# Examples

Each folder holds an `input.csv` and an `expected_output.md`. These are the regression tests. Rerun
all of them after any edit to `SKILL.md`.

The expected files cover the report only. They leave out the closing sentences and the "What the full
version does" section. This skill has no date logic, so no `as_of_date` is needed.

| Folder | Config | What it tests |
|---|---|---|
| `01_each_check` | Default | Every check firing at least once, plus rows that pass and a blank record row |
| `02_edge_cases` | Default | Padded values. `Paid Search` in any case passing. `Other Events` usable but off the list (D) while `Other` is a placeholder. `N/A`, `-`, `?`, `NULL` as placeholders. Whitespace-only source (A). `n/a`, whitespace and `-` as empty detail. `none of the above` filled in. `Google` not matching `Paid Search`. Two blank record rows |
| `03_hubspot` | `platform: hubspot_contacts` | The HubSpot contacts preset and its headers |
| `04_salesforce` | `platform: salesforce_leads` | The Salesforce leads preset and its headers |
| `05_columns_not_set` | Default, with `detail_fields` and `allowed_sources` emptied | Checks C and D skipped, shown as `Skipped` and named in the summary |
| `06_clean_list` | Default | A clean list, giving `No flagged records.` and `None.` |
| `07_coverage_exactly_90` | Default | 9 of 10 usable is exactly 90%, so check E passes |
| `08_coverage_just_under_90` | Default | 17 of 19 is 89% (rounded down), so check E flags |
| `09_marketo` | `platform: marketo_leads` | The Marketo leads preset. `Web Page Fill-out` is usable but off the default list |
| `10_pardot` | `platform: pardot_prospects` | The Pardot prospects preset |
| `sample_data_expected_output.md` | Default | The report for `../sample_data.csv` (40 rows, 27 flagged) |

For 05, set `detail_fields` and `allowed_sources` to empty lists before running it.

The preset examples need `platform` set. The headers in those presets are unverified, so a live export
may need them renamed. The HubSpot companies, Salesforce contacts and Pardot-style variants share the
same logic and have no example of their own.
