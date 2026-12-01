# Examples

Each folder holds an `input.csv` and an `expected_output.md`. These are the regression tests. Rerun
all of them after any edit to `SKILL.md`.

The expected files cover the report only. They leave out the closing sentences and the "What the full
version does" section.

| Folder | Config | What it tests |
|---|---|---|
| `01_each_check` | Default | Every check firing at least once, plus rows that pass. A blank status passes, a status of `true` is suppressed, and `info-uk` is not a role address |
| `02_edge_cases` | Default | Invalid formats (double `@`, no local part, leading dot, double dot, one letter ending, a space, a trailing dot, no dot in the domain), a three-row duplicate group, a duplicate between invalid addresses, padded and mixed case values, a whitespace-only email not checked, a status written ` Opted Out `, `YES`, `N`, and a first name of only spaces |
| `03_hubspot` | `platform: hubspot` | The HubSpot preset and its headers, with a `true` status |
| `04_salesforce` | `platform: salesforce` | The Salesforce preset and its headers, with an `Email Opt Out` of `1` |
| `05_marketo` | `platform: marketo` | The Marketo preset and its headers, with a `Yes` status and a comma-separated pair of addresses |
| `06_pardot` | `platform: pardot` | The Pardot preset and its headers, with an `Opted Out` of `1` |
| `07_columns_not_set` | Default, with `first_name` and `status` blank | Checks D and E skipped, shown as `Skipped` in the table and named in the summary. Checks A, B and C still run on the email alone, and a row with a blank email is not checked |
| `08_clean_list` | Default | A clean list, giving `No flagged rows.` and `None.` |
| `sample_data_expected_output.md` | Default | The report for `../sample_data.csv` (30 rows, 14 flagged) |

For 07, the input has only an email column and a notes column, so set `first_name` and `status` to
blank before running it.

The four preset examples need `platform` set. The headers in those presets are unverified, so a live
export may need them renamed.
