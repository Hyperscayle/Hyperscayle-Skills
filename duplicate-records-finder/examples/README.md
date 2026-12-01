# Test examples

Each folder holds a small `input.csv` and the exact report the skill should produce from it.
Run every example after you edit `SKILL.md`. If the report does not match, the edit changed
behavior.

Example 01 and the sample file use the default CONFIG. Example 02 is a company file:
`record_name: "Company Name"`, `email`, `name` and `company` blank, `domain: "Domain"`,
`company_name: "Company Name"`. Examples 03 to 06 use the preset named in the folder
(`platform: "hubspot"`, `"salesforce"`, `"marketo"`, `"pardot"`). The expected files cover the
report only. They leave out the closing "what to fix first" sentences and the "What the full
version does" section, since those are fixed text or free text.

| Folder | What it tests |
|---|---|
| `01_default` | Email match ignoring capitals, phone match with and without a country code and formatting, name and company match ignoring endings (`Co` and `Company`), a group of three, a phone with too few digits, a blank owner, a record in no group, checks D and E skipped |
| `02_companies` | Company file: domain match ignoring `www`, `https://`, a trailing slash and page paths, company name match ignoring punctuation and endings, a similar name that must not match (`Cedar Holdings`), a phone-only group, a blank owner, checks A and C skipped |
| `03_hubspot_headers` | HubSpot preset: its header names, an email match across two owners, a phone match with different formatting, check C skipped |
| `04_salesforce_headers` | Salesforce preset: a name and company match, an email match and a phone match, each forming its own group |
| `05_marketo_headers` | Marketo preset: an exact repeat on email and phone, a phone with too few digits |
| `06_pardot_headers` | Pardot preset: one group built from two different checks (email links two records, phone links two more), a country-code phone |
| `sample_data_expected_output.md` | The expected report for `../sample_data.csv` with the default CONFIG |
