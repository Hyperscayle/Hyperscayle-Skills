# Examples

Each folder holds an input and an `expected_output.md`. Run the skill on the input with the config shown,
then compare the report with the expected file. The expected files cover the report only. They leave out
the sentences after the report and the closing "What the full version does" section.

All examples use `as_of_date: "2026-11-24"`.

| Folder | Input | `platform` | What it tests |
|---|---|---|---|
| `01_notes_only` | `input.md` | blank | Every notes key filled, roles named in notes, no export |
| `02_conflicts` | `input.md` | blank | Two documents disagree on the ramp plan and the first week. Both blanked and shown |
| `03_hubspot_export` | `input.csv` | `hubspot` | An export fills only `roles_seen` |
| `04_salesforce_export` | `input.csv` | `salesforce` | Same, with the Salesforce `Role` column |
| `05_role_list_conflict` | `input.md` | blank | Two documents give different role lists. `roles_named` blanked |
| `06_notes_plus_export` | `input_notes.md` and `input.csv` | `hubspot` | An export role no note names is shown under "Does not match" |
| `07_no_secrets_invented` | `input.md` | blank | Quota figures, logins, compensation and individual names are left out, with a one-line note |
| `08_salesforce_case_and_blank` | `input.csv` | `salesforce` | Case-only duplicates merged, blank role cells skipped, header matched ignoring case |
