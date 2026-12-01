# Test examples

Each folder holds a small CSV (`input.csv`) and the exact report the skill should produce
(`expected_output.md`). Run every example after you edit `SKILL.md`. If the report does not match,
the edit changed behavior.

All examples use `as_of_date: "2026-11-24"`. Examples 01 and 02 use the default CONFIG: a 90 day
renewal window, 30 days without contact, a 30% usage drop, 3 open tickets and 2 contacts, with `Churned`
and `Inactive` as inactive statuses. The expected files cover the report only. They leave out the
closing "which accounts to call first" sentences and the "What the full version does" section, since
those are fixed text or free text.

| Folder | What it tests |
|---|---|
| `01_each_check` | Each check on its own and together. A renewal exactly 90 days away flagged, and one 91 days away passing. A last contact exactly 30 days ago passing. Usage down exactly 30% passing and exactly 40% flagged. Exactly 3 open tickets passing. A blank owner. An inactive account skipped. A row with every optional value blank (quiet skips, 0 contacts flagged). An unreadable date, an unreadable count and unreadable usage. An account with a status of `At Risk` still reviewed |
| `02_formats_and_edges` | Dates written as `Dec 10, 2026`, a slash date, a timestamp, `3 Nov 2026`, `Q3`, and an invalid date under MDY. Usage written as `"1,200"`, usage that dropped by half, a usage value of 0 against 0 (skipped), a negative usage value, a count of `2.5`, a count written as `three`, a blank previous usage, a lowercase `active` and `inactive` status, a blank account name, a renewal and last contact both on the as of date, and a last contact date with a time |
| `03_hubspot_headers` | HubSpot preset: `Company name`, `Company owner`, `Lifecycle Stage`, `Last Contacted` and `Number of Associated Contacts` columns |
| `04_salesforce_headers` | Salesforce preset: `Account Owner`, `Type`, `Last Activity` and `Open Cases` columns, slash dates |
| `05_custom_no_usage` | Custom column names, a 30 day renewal window, 14 days without contact, a limit of 1 open ticket, a minimum of 3 contacts, a custom inactive status (`Left`), and no usage columns, so check C is reported as skipped |
| `sample_data_expected_output.md` | The expected report for `../sample_data.csv` with the default CONFIG |
