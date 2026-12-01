# Test examples

Each folder holds a small CSV (`input.csv`) and the exact report the skill should produce
(`expected_output.md`). Run every example after you edit `SKILL.md`. If the report does not match,
the edit changed behavior.

All examples use `as_of_date: "2026-11-24"`. Examples 01, 02 and 06 use the default CONFIG: stages
Qualified, Discovery, Proposal and Negotiation, with Proposal as the first late stage, a minimum of 2
contacts, 21 days since the last meeting, a 14 day near close window, a size multiple of 3, and at
least 5 deals with an amount for check E. The expected files cover the report only. They leave out the
closing "which deals to open first" sentences and the "What the full version does" section, since
those are fixed text or free text.

| Folder | What it tests |
|---|---|
| `01_each_check` | Each check on its own and together. A last meeting exactly 21 days ago passing. A close date exactly 14 days away flagged, and one 15 days away passing. Early stage deals with one contact not flagged by A. A blank owner. A blank stage and an unknown stage. An unreadable contact count and an unreadable amount. A blank close date. A closed deal skipped. The median line |
| `02_formats_and_edges` | Amounts written as `$45,000`, `€50,000.50`, `£40000` and `38 000`, a negative amount, a month name date, a timestamp, a `24 Nov 2026` close date (today, so "0 days"), `Q4` and `TBD` as dates, a contact count of 0, a blank count (quiet skip), `3.5` as a count, a next step of only spaces, a lowercase stage and closed stage, a blank deal name, a median from an even number of deals, and a meeting date after the as of date |
| `03_hubspot_headers` | HubSpot preset: `Deal owner` and `Number of Associated Contacts` columns, HubSpot stage names with `Presentation Scheduled` as the first late stage |
| `04_salesforce_headers` | Salesforce preset: stage names with slashes, `Proposal/Price Quote` as the first late stage, amounts like `"$40,000"`, slash dates |
| `05_custom_thresholds` | Three custom stages, late stage from Active, a minimum of 3 contacts, a 10 day meeting limit, a 7 day near close window, a size multiple of 2, a custom closed stage (`Done`) and custom column names. A meeting exactly 10 days ago passing |
| `06_few_deals` | Only 3 deals with an amount, so check E is skipped and the median shows `n/a` |
| `sample_data_expected_output.md` | The expected report for `../sample_data.csv` with the default CONFIG |
