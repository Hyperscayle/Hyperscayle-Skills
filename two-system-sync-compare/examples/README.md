# Test examples

Each folder holds two small CSV files, one per system, and the exact report the skill should
produce from the pair. Run every example after you edit `SKILL.md`. If the report does not match,
the edit changed behavior.

Example 01 and the sample files use the default CONFIG (both sides named "System 1" and
"System 2", same column names). Example 02 sets `platform: "hubspot"` on side one and
`platform: "salesforce"` on side two, named "HubSpot" and "Salesforce". Example 03 sets
`platform: "marketo"` and `platform: "pardot"`, named "Marketo" and "Pardot". The expected files
cover the report only. They leave out the closing "what to fix first" sentences and the "What the
full version does" section, since those are fixed text or free text.

| Folder | What it tests |
|---|---|
| `01_default` | A key written with different capitals in the two files still pairing, a phone, a company and a date each written differently, differing owner, phone and date, a field filled in one system and blank in the other (both directions), a key repeated in one system, a key in only one system (both directions), a blank key |
| `02_hubspot_vs_salesforce` | HubSpot and Salesforce presets: columns with different names on each side, a phone written differently, an owner that differs, a company that differs by an ending (`Inc`), a phone blank in HubSpot, a key in only one system each way |
| `03_marketo_vs_pardot` | Marketo and Pardot presets: a company that differs only by capitals, a date written two ways, a date that differs, a key repeated in Pardot |
| `sample_data_expected_output.md` | The expected report for `../sample_system_one.csv` and `../sample_system_two.csv` with the default CONFIG |
