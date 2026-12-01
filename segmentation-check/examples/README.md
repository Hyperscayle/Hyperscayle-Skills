# Examples

These are the regression tests for the skill. Rerun all of them after any edit to `SKILL.md`. Each
folder has an `input.csv` and an `expected_output.md` (the report only, without the closing sentences
or the "What the full version does" section). All use the default config unless the table says
otherwise.

| Folder | Config | What it tests |
|---|---|---|
| 01_all_flags | default | Every check flags |
| 02_all_pass | default | Every check passes |
| 03_band_edges | default | Sizes exactly at a band's min and max, and one past |
| 04_text_cleanup | default | Spaces and case in owner names are ignored |
| 05_unreadable_sizes | default | Unreadable sizes: checks B and D skipped, C still runs |
| 06_no_owner_column | `columns.owner` blank | Checks C and D skipped |
| 07_blank_record_rows | default | Blank record values go in "Rows not checked" |
| 08_empty_owner_band | custom bands: Small 1-99 [Dana Ortiz], Large 100+ [] | Band with no owners flags check E |
| 09_hubspot | `platform: hubspot_companies` | HubSpot preset headers |
| 10_salesforce | `platform: salesforce_accounts` | Salesforce preset headers |
| 11_marketo | `platform: marketo_leads` | Marketo preset headers |
| 12_pardot | `platform: pardot_prospects` | Pardot preset headers |

`sample_data.csv` holds 40 fake records. `sample_data_expected_output.md` is its report.

Notes:

- The preset header names are unverified. Check them against a real export before relying on them.
- The band sizes and owner names are placeholders.
