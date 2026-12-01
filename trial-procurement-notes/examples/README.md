# Examples

Each folder holds an input and an `expected_output.md`. All examples use `as_of_date: "2026-11-24"`.
The expected file covers the report only, not the closing sentences or the "What the full version does"
section.

| Folder | Input | `platform` | What it tests |
|---|---|---|---|
| 01_notes_only | input_notes.md | blank | Notes fill the keys they cover, `trial_statuses_seen` is the only gap listed |
| 02_conflicts | input_notes.md | blank | Two documents disagree on two keys, both blanked and shown |
| 03_hubspot_export | input.csv | hubspot | An export fills only `trial_statuses_seen` |
| 04_salesforce_export | input.csv | salesforce | Same, with Salesforce headers |
| 05_status_list_conflict | input_notes.md | blank | Two lists of statuses disagree, `trial_statuses_named` blanked |
| 06_notes_plus_export | input_notes.md and input.csv | hubspot | A status in the export that no note names |
| 07_no_secrets_invented | input_notes.md | blank | Prices, contract terms and individual names are left out, nothing is invented |
| 08_salesforce_case_and_blank | input.csv | salesforce | Case-only merges and blank status cells |
