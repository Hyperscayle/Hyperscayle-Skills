# Test examples

Each folder holds a small CSV (`input.csv`) and the exact report the skill should produce
(`expected_output.md`). Run every example after you edit `SKILL.md`. If the report does not match,
the edit changed behavior.

All examples use `as_of_date: "2026-11-24"`. Examples 01 to 04 use the default period (the fourth
quarter, 2026-10-01 to 2026-12-31, so day 55 of 92), the default thresholds (3 times coverage, 80%
pace, 40% single deal, 60% in the last 14 days), and these targets: Dana Cole 300,000, Eli Park
250,000, Fay Reed 200,000. Example 02 changes the targets, and example 05 changes everything. The
expected files cover the report only. They leave out the closing "what to look at first" sentences
and the "What the full version does" section, since those are fixed text or free text.

| Folder | What it tests |
|---|---|
| `01_each_check` | Every check firing across the owners. Coverage exactly 3.0x passing. A single deal at 39.7% of pipeline passing. A won deal and an open deal outside the period. Lost deals skipped. An unreadable open amount, a blank won amount and an unreadable close date. All three E reasons. An owner with no target and a blank owner (the "No target set" line). The team row |
| `02_formats_and_edges` | Different targets (100,000, 50,000 and 80,000). Amounts written as `$60,000`, `€9,000.50`, `£10,000` and `120 000`, a negative amount, dates in slash, month name and timestamp formats. A won deal closed exactly on the as of date (counts). A won deal closed after it (outside the period). A lowercase stage. A blank stage treated as open. A target already met (`Target met`). A deal closing on the as of date counting as pipeline. A half-unit total rounding up |
| `03_hubspot_headers` | HubSpot preset: `Deal owner` and `Deal Stage` columns |
| `04_salesforce_headers` | Salesforce preset: `Opportunity Name` and `Opportunity Owner` columns, amounts like `"$100,000"`, slash dates |
| `05_custom_month` | A one-month period (2026-11-01 to 2026-11-30, day 24 of 30), custom column names, custom won and lost stages, targets of 60,000 and 50,000, minimum coverage 2, pace 90%, single deal limit 50%, a 7 day back load window at 50% |
| `sample_data_expected_output.md` | The expected report for `../sample_data.csv` with the default period and thresholds and five owner targets: Dana Cole 300,000, Eli Park 250,000, Fay Reed 200,000, Gus Lane 250,000, Hana Moss 200,000 |
