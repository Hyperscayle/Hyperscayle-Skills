# Test examples

Each folder holds a small `input.csv` and the exact report the skill should produce from it.
Run every example after you edit `SKILL.md`. If the report does not match, the edit changed
behavior.

Example 01 uses the default CONFIG. Example 02 sets
`allowed_sources: ["Paid Search", "Organic Search", "Referral", "Event"]`. Examples 03 to 06 use the
preset named in the folder (`platform: "hubspot"`, `"salesforce"`, `"marketo"`, `"pardot"`) with no
allowed list. The expected files cover the report only. They leave out the closing "what to fix
first" sentences and the "What the full version does" section, since those are fixed text or free
text.

| Folder | What it tests |
|---|---|
| `01_default` | Blank source, placeholders (`Unknown`, lowercase `other`), spelling variants (`paid search`, `Paid-Search`), a spelling tie that is not guessed, a blank name, a blank owner, checks C and E skipped |
| `02_allowed_and_detail` | Allowed list: a value not on it, a misspelling (`Referal`) not on it, a case variant of an allowed value, missing detail on a real source, blank and placeholder sources |
| `03_hubspot_headers` | HubSpot preset: its header names, a case variant, a placeholder, a blank source, missing detail |
| `04_salesforce_headers` | Salesforce preset: no detail column set (check E skipped with its own message), a placeholder, a blank source |
| `05_marketo_headers` | Marketo preset: an all-capitals variant, a placeholder, a blank source, missing detail |
| `06_pardot_headers` | Pardot preset: a hyphen variant and a spelling tie |
| `sample_data_expected_output.md` | The expected report for `../sample_data.csv` (default CONFIG) |
