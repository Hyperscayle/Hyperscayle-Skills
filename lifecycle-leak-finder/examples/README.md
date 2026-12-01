# Test examples

Each folder holds a small `input.csv` and the exact report the skill should produce from it.
Run every example after you edit `SKILL.md`. If the report does not match, the edit changed
behavior.

Examples 01 and 02 use the default CONFIG. Examples 03 to 06 use the preset named in the folder
(`platform: "hubspot"`, `"salesforce"`, `"marketo"`, `"pardot"`). All examples use `as_of_date: "2026-11-24"`. The expected files cover the
report only. They leave out the closing "what to fix first" sentences and the "What the full
version does" section, since those are fixed text or free text.

| Folder | What it tests |
|---|---|
| `01_each_check` | Each check failing alone and together, exactly 30 vs 29 days, the same date on two stages passing, closed stages skipped (including a trailing space and lowercase), blank owner, blank name, an all-clear owner |
| `03_hubspot_headers` | HubSpot preset: its header names and stage values, two closed stages, a blank owner passing |
| `04_salesforce_headers` | Salesforce preset: status values with spaces and hyphens as stages, a converted lead skipped, check E |
| `05_marketo_headers` | Marketo preset: checks A, C and E with its header names |
| `06_pardot_headers` | Pardot preset: checks A, B and D with its header names |
| `sample_data_expected_output.md` | The expected report for `../sample_data.csv`, with the same as of date |
| `02_unreadable_and_blank` | Month name, slash and time-of-day dates, unreadable dates (`TBD`, `Q1 2027`, `46300`, `31/12/2026`), unknown stage, blank stage, an unreadable current-stage date skipping A and B, a future stage date passing |
