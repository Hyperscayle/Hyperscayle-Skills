# Examples

Each folder holds an input and an `expected_output.md`. Run the skill on the input with the config shown,
then compare the report with the expected file. The expected files cover the report only. They leave out
the sentences after the report and the closing "What the full version does" section.

All examples use `as_of_date: "2026-11-24"`.

| Folder | Input | `platform` | What it tests |
|---|---|---|---|
| `01_notes_only` | `input.md` | blank | Every notes key filled, partner types named in notes, no export |
| `02_conflicts` | `input.md` | blank | Two documents disagree on deal registration and partner reviews. Both blanked and shown |
| `03_hubspot_export` | `input.csv` | `hubspot` | An export fills only `partner_types_seen` |
| `04_salesforce_export` | `input.csv` | `salesforce` | Same, with the Salesforce `Account Type` column |
| `05_type_list_conflict` | `input.md` | blank | Two documents give different partner type lists. `partner_types_named` blanked |
| `06_notes_plus_export` | `input_notes.md` and `input.csv` | `hubspot` | An export partner type no note names is shown under "Does not match" |
| `07_no_secrets_invented` | `input.md` | blank | Commission rates, logins, contract terms and individual names are left out, with a one-line note |
| `08_salesforce_case_and_blank` | `input.csv` | `salesforce` | Case-only duplicates merged, blank type cells skipped, header matched ignoring case |
