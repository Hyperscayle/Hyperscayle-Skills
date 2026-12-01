# Test examples

Each folder holds a small CSV (`input.csv`) and the exact report the skill should produce
(`expected_output.md`). Run every example after you edit `SKILL.md`. If the report does not match,
the edit changed behavior.

Examples 01 to 04 use the default profile: Software, Financial Services and Healthcare, 50 to 1,000
employees, United States and Canada, revenue of at least 5,000,000, and `Example Client Inc` on the
do-not-target list. The expected files cover the report only. They leave out the closing sentences
and the "What the full version does" section, since those are fixed text or free text.

| Folder | What it tests |
|---|---|
| `01_each_check` | Each check alone and together. Exactly 50 and exactly 1,000 employees passing, 1,001 flagging. Revenue of exactly 5,000,000 passing, 4,999,999 flagging. A company failing A, B, C and D at once. The do-not-target list. A blank name. Unreadable `50+` and `5M` |
| `02_formats_and_edges` | Lowercase industry and country matching. `USA` and `Software Services` not matching. Employees as `"1,200"` and `5 0`. Revenue with `$`, `€`, `£`, spaces and cents. Revenue of 0 flagged. Unreadable `2.5`, `1k`, `n/a`, `-5` and `-1`. Blank industry, country, employees and revenue. 1 employee and 0 employees. A padded do-not-target name. Two companies with the same name, in row order |
| `03_hubspot_headers` | HubSpot preset: `Company name`, `Number of employees` and `Country/Region` columns, an unreadable `5k` |
| `04_salesforce_headers` | Salesforce preset: `Account Name`, `Billing Country` columns, an unreadable `$4.5M` |
| `05_custom` | Custom column names (`Org`, `Headcount`, `Nation`), no industry or revenue column. Checks A and D skipped. An upper limit only (500). Countries Germany and France. Do-not-target `Acme Rival`. An unreadable `about 200`, a blank headcount and a blank country |
| `sample_data_expected_output.md` | The expected report for `../sample_data.csv` with the default CONFIG |

To run example 05, set `columns` to `company: Org`, `employees: Headcount`, `country: Nation`, leave
`industry` and `revenue` blank, and set the profile to: no target industries, no minimum employees,
maximum 500, countries Germany and France, no revenue minimum, do-not-target `Acme Rival`.
