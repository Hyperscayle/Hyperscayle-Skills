# Examples

Each folder holds an input and an `expected_output.md`. These are the regression tests. After any edit to
`SKILL.md`, run every example with the skill loaded and compare the report with the expected file. The
expected files cover the report only, not the closing section. Set `as_of_date` to `2026-11-24` for all of them.

| Folder | Input | `platform` | What it tests |
|---|---|---|---|
| 01_notes_only | `input.md` | blank | Notes fill the text keys and the named outcomes. No export, so `call_outcomes_seen` is listed as missing. |
| 02_conflicts | `input_a.md`, `input_b.md` | blank | Two documents disagree on the recording rule and on the outcome list. Both keys are blanked and shown side by side. |
| 03_hubspot_export | `input.csv` | `hubspot` | An export fills only `call_outcomes_seen`. Call titles, contact names, owners and dates are not copied. |
| 04_salesforce_export | `input.csv` | `salesforce` | The same test with Salesforce call headers. |
| 05_salesforce_case_and_blank | `input.csv` | `salesforce` | Case-only variants merge to the first-seen spelling. Blank cells are skipped and listed. |
| 06_hubspot_notes_plus_export | `input_notes.md`, `input.csv` | `hubspot` | An outcome in the export that no note names is shown under "Does not match". |
| 07_no_secrets_invented | `input.md` | blank | Call quotes, recording links, logins, keys and individual names are left out and noted. Nothing is invented. |
| 08_nothing_found | `input.md` | blank | Material with nothing about AI or calls. Every key is blank and the report says `Nothing was found.` |
