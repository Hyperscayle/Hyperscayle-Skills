# Test examples

Each folder holds a small CSV (`input.csv`) and the exact report the skill should produce
(`expected_output.md`). Run every example after you edit `SKILL.md`. If the report does not match,
the edit changed behavior.

All examples use `as_of_date: "2026-11-24"` and the default thresholds (assign 1 day, first touch
2 days, owner changes 2). Examples 01, 02 and 07 use the default CONFIG columns, with the default
closed statuses `Converted`, `Disqualified` and `Closed`. Examples 03 to 06 set `platform` to the
named CRM. The expected files cover the report only. They leave out the closing "what to fix first"
sentences and the "What the full version does" section, since those are fixed text or free text.

| Folder | What it tests |
|---|---|
| `01_each_check` | One record failing each check on its own, one failing several, values sitting exactly at each threshold (they pass), a record created today, a record created 1 day ago, two closed records skipped |
| `02_unreadable_and_blank` | A blank create date, `TBD`, a spreadsheet serial number, `Q1 2027`, an invalid date under MDY, a non-numeric change count, a blank change count (quiet skip), a future create date, a blank record name, a blank status, slash dates, month name dates, timestamps, a lowercase closed status |
| `03_hubspot_headers` | HubSpot preset: timestamps in the created and assigned dates, `Open Deal` skipped as closed |
| `04_salesforce_headers` | Salesforce preset: slash dates, `Closed - Converted` skipped |
| `05_marketo_headers` | Marketo preset: month name dates, `Disqualified` skipped |
| `06_pardot_headers` | Pardot preset: `Converted` skipped |
| `07_no_count_column` | `owner_change_count` left blank in CONFIG: check E is reported as skipped |
| `sample_data_expected_output.md` | The expected report for `../sample_data.csv` with the default CONFIG |
