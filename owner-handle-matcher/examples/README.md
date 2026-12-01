# Test examples

Each folder holds two small CSVs (`input_owners.csv` and `input_handles.csv`) and the exact report
the skill should produce (`expected_output.md`). Run every example after you edit `SKILL.md`. If the
report does not match, the edit changed behavior.

The expected files cover the report only. They leave out the closing sentences and the "What the full
version does" section, since those are fixed text or free text.

| Folder | CONFIG to set | What it tests |
|---|---|---|
| `01_each_check` | Default | Matched owners, an owner with no handle (A), a handle with no owner (B), an email with two handles (C), a handle shared by two emails (D) |
| `02_formats_and_edges` | Default | Upper and lower case and padding in emails. A quoted name with a comma. A blank owner name. An owner with a blank email. An unreadable owner email. Two owners with the same email. An unreadable handle email. A handle row with a blank email left out |
| `03_hubspot_headers` | `platform: hubspot` | HubSpot preset: `Name` and `Email` owner columns |
| `04_salesforce_headers` | `platform: salesforce` | Salesforce preset: `Full Name` and `Email`, a quoted name with a comma, a handle shared by two emails (B and D) |
| `05_custom` | Custom columns | Owner columns `Rep` and `Mail`, handle columns `Work Email` and `Slack Name`. An email with two handles (C) |
| `sample_data_expected_output.md` | Default | The expected report for `../sample_owners.csv` and `../sample_handles.csv` |

Examples 01, 02 and the sample data use the default CONFIG: owners columns `Owner Name` and
`Owner Email`, handles columns `Email` and `Chat Handle`.

To run example 03, set `platform` to `hubspot`. To run example 04, set `platform` to `salesforce`.

To run example 05, set `owners_columns` to `name: Rep` and `email: Mail`, and `handles_columns` to
`email: Work Email` and `handle: Slack Name`.
