# Test examples

Each folder holds a small `input.csv` and the exact report the skill should produce from it.
Run every example after you edit `SKILL.md`. If the report does not match, the edit changed
behavior.

Example 01 uses the default CONFIG. Example 02 and the sample file set
`number_fields: ["Amount"]` and `allowed_values: { "Lifecycle Stage": ["Lead", "Customer"] }`.
Examples 03 to 06 use the preset named in the folder (`platform: "hubspot"`, `"salesforce"`,
`"marketo"`, `"pardot"`). The expected files cover the report only. They leave out the closing
"what to fix first" sentences and the "What the full version does" section, since those are fixed
text or free text.

| Folder | What it tests |
|---|---|
| `01_default` | Blank required field, a blank key (also a "Rows that need a look" line), duplicate keys that differ by capitals and a trailing space, unreadable dates (`TBD`, `31/12/2026`), a readable slash date, a blank non-required date passing, blank owner, checks D and E skipped |
| `02_numbers_and_lists` | Readable numbers (`1500`, `$1,200.50`, `-50`, `0`), unreadable numbers (`TBD`, `12%`, `1e3`), a value not on the list, a capitals mismatch (`lead`), blank values passing, records failing two checks at once |
| `03_hubspot_headers` | HubSpot preset: its header names, a duplicate key across two owners, a blank owner, an unreadable date |
| `04_salesforce_headers` | Salesforce preset: a blank email that is also the key, an impossible date (`2/30/2026`), a duplicate of an earlier row |
| `05_marketo_headers` | Marketo preset: a duplicate key, a date missing its comma (`Feb 3 2026`), a blank owner |
| `06_pardot_headers` | Pardot preset: a spreadsheet serial number as a date, a duplicate key that differs by capitals |
| `sample_data_expected_output.md` | The expected report for `../sample_data.csv` with the settings above |
