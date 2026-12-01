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
| `01_each_check` | Each check failing alone and together, a score at the edge of each threshold, a qualified date with and without an action, an all-pass file |
| `02_unreadable_and_blank` | Blank score, blank stage, a blank owner and a blank name, case and padding, a decimal score, month name, ISO with time and slash dates, unreadable scores (`High`, `85%`, `1,200`, `N/A`), unreadable dates (`TBD`, `31/12/2026`, `46300`, `Q1 2027`), check E skipped for too few scored records |
| `03_hubspot_headers` | HubSpot preset: its header names, a stage not in either list, a blank score, a blank stage |
| `04_salesforce_headers` | Salesforce preset: its header names, a quoted comma in a name, an unreadable score (`85%`) |
| `05_marketo_headers` | Marketo preset: its header names, no score limits so check C is skipped, an unreadable score and date on one row |
| `06_pardot_headers` | Pardot preset: its header names, no date columns so check D is skipped |
| `sample_data_expected_output.md` | The expected report for `../sample_data.csv`, including check E flagging one score shared by 12 records |

Preset examples skip the checks their preset has no columns or limits for, and the report says
which ones in the "Checks skipped" line.
