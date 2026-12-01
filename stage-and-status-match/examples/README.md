# Test examples

Each folder holds a small `input.csv` and the exact report the skill should produce from it.
Run every example after you edit `SKILL.md`. If the report does not match, the edit changed
behavior.

Examples 01 and 02 use the default CONFIG. Examples 03 to 06 use the preset named in the folder
(`platform: "hubspot"`, `"salesforce"`, `"marketo"`, `"pardot"`). The expected files cover the
report only. They leave out the closing sentences and the "What the full version does" section,
since those are fixed text or free text.

| Folder | What it tests |
|---|---|
| `01_each_check` | Each check failing alone and together, a closed status with and without a date, an open status with a date, an all-clear owner |
| `02_unreadable_and_blank` | Blank stage, status and both, a blank owner and a blank name, case and padding, month name, ISO with time and slash dates, unreadable dates (`TBD`, `31/12/2026`, `46300`), a stage not in the list |
| `03_hubspot_headers` | HubSpot preset: its header names, a stage not in the list, a blank status |
| `04_salesforce_headers` | Salesforce preset: Stage against Forecast Category, a quoted comma in a name |
| `05_marketo_headers` | Marketo preset: its header names, a stage not in the list, a blank stage |
| `06_pardot_headers` | Pardot preset: its header names, mismatches in two stages |
| `sample_data_expected_output.md` | The expected report for `../sample_data.csv` |

The preset examples have no closed date column, so the report says checks B and C were skipped.
