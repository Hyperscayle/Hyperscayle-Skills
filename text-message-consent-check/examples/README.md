# Examples

Each folder holds an `input.csv` and an `expected_output.md`. These are the regression tests. Rerun
all of them after any edit to `SKILL.md`.

The expected files cover the report only. They leave out the closing sentences and the "What the full
version does" section. All examples use `as_of_date: 2026-11-24`, so set that in CONFIG before running.

| Folder | Config | What it tests |
|---|---|---|
| `01_each_check` | Default | Every check firing at least once, plus rows that pass. An opt-out followed by a later re-consent passes, an opted out person passes, a pending person passes, and a blank contact is not checked |
| `02_edge_cases` | Default | The 730 and 729 day boundaries for D, an opt-out on the same day as consent, a re-consent the day after, a blank consent date with an opt-out date, unreadable and future dates for both date columns, a row with two unusable dates, padded and mixed case statuses, a status written ` Maybe  Later `, a whitespace-only phone and contact, and a person who fails both B and C |
| `03_hubspot` | `platform: hubspot` | The HubSpot preset and its headers |
| `04_salesforce` | `platform: salesforce` | The Salesforce preset and its headers |
| `05_marketo` | `platform: marketo` | The Marketo preset and its headers, with one blank contact |
| `06_pardot` | `platform: pardot` | The Pardot preset and its headers |
| `07_columns_not_set` | Default, with `consent_date` and `opt_out_date` blank | Checks B, C and D skipped, shown as `Skipped` in the table and named in the summary. Checks A and E still run |
| `08_clean_list` | Default | A clean list, giving `No flagged rows.` and `None.` |
| `09_no_consent_date_column` | Default, with `consent_date` blank | Checks B and D skipped. Check C still runs, and flags every consented person with an opt-out date because there is no consent date to show a re-consent |
| `sample_data_expected_output.md` | Default | The report for `../sample_data.csv` (30 rows, 10 flagged) |

For 07, the input has only an email column, a phone column, a status column and a notes column, so set
`consent_date` and `opt_out_date` to blank before running it. For 09, set only `consent_date` to blank.

The four preset examples need `platform` set. The headers in those presets are unverified, so a live
export may need them renamed.
