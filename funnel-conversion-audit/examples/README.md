# Test examples

Each folder holds a small CSV (`input.csv`) and the exact report the skill should produce
(`expected_output.md`). Run every example after you edit `SKILL.md`. If the report does not match,
the edit changed behavior.

All examples use `as_of_date: "2026-11-24"`. The default floors are 20, 40 and 50 percent, and the
default thresholds are 30 days, 20 points, 10 percent skipped. Examples 01 and 03 to 06 set
`min_records` to 3 so the files stay small. Example 02 uses the default of 5. Examples 03 to 06 set
`platform` to the named CRM (Salesforce has three stages and floors of 20 and 50). The expected files
cover the report only. They leave out the closing "what to fix first" sentences and the "What the
full version does" section, since those are fixed text or free text.

| Folder | What it tests |
|---|---|
| `01_each_check` | Every check firing: team below floor (A), owner below floor (B), owner far below team (C), too few records for owners (D), skipped stage dates (E). A rate exactly at the floor passing. Records too recent to count. An owner with only recent records ("Too recent to judge"). A blank owner. An unreadable date and an all blank row |
| `02_unreadable_and_blank` | Default `min_records` of 5. A team transition with 0 old enough records (D). Timestamps, slash dates, month name dates, a spreadsheet serial number, `Q1 2027`, an invalid date under MDY, all blank rows, a future date, and a record exactly 30 days old (counts) next to one 29 days old (does not) |
| `03_hubspot_headers` | HubSpot preset with `Became a ... Date` columns and timestamps |
| `04_salesforce_headers` | Salesforce preset: three stages, floors of 20 and 50, slash dates |
| `05_marketo_headers` | Marketo preset: month name dates |
| `06_pardot_headers` | Pardot preset: ISO dates |
| `07_custom_stages` | Three custom stages, floors of 50 and 30, `min_age_days` 14, `min_records` 4, `owner_gap_points` 10, `max_skipped_percent` 25, and an owner column named `Account Manager` |
| `sample_data_expected_output.md` | The expected report for `../sample_data.csv` with the default CONFIG |
