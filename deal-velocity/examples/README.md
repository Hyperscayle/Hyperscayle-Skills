# Test examples

Each folder holds a small CSV (`input.csv`) and the exact report the skill should produce
(`expected_output.md`). Run every example after you edit `SKILL.md`. If the report does not match,
the edit changed behavior.

All examples use `as_of_date: "2026-11-24"`. Examples 01 and 02 use the default CONFIG: stage limits
of 14, 21, 21 and 14 days, 90 days open, and `Closed Won` and `Closed Lost` as closed stages. Examples
03 and 04 set `platform` to `hubspot` and `salesforce`. Example 05 uses custom stages. The expected
files cover the report only. They leave out the closing "what to move first" sentences and the "What
the full version does" section, since those are fixed text or free text.

| Folder | What it tests |
|---|---|
| `01_each_check` | Each check on its own and together. A deal exactly at a limit passing (21 days in Discovery, 14 in Negotiation). A deal flagged by D skipping C. A blank owner. A blank stage and an unknown stage. An unreadable date. Closed deals skipped. The days in each stage table, including averages |
| `02_unreadable_and_blank` | Timestamps, slash dates, month name dates, a spreadsheet serial number, `Q1 2027`, an invalid date under MDY, a future stage date, a lowercase stage and closed stage, a blank deal name, a blank current stage date (E), an unreadable current stage date (no A, no E), a stage with no measured deals (`n/a`), and a half-day average rounding up |
| `03_hubspot_headers` | HubSpot preset: `Deal owner`, `Date entered ...` columns and timestamps |
| `04_salesforce_headers` | Salesforce preset: `Opportunity Name`, stage names with slashes, slash dates |
| `05_custom_stages` | Three custom stages with limits of 7, 10 and 5, `max_open_days` of 30, a custom closed stage (`Done`), and custom column names |
| `sample_data_expected_output.md` | The expected report for `../sample_data.csv` with the default CONFIG |
