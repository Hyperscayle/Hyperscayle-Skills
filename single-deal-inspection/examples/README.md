# Examples

These are the regression tests for the skill. Rerun all of them after any edit to `SKILL.md`. Each
folder has an `input.csv`, a `deal.txt` (the deal to inspect, as the user would say it) and an
`expected_output.md` (the report only, without the closing sentences or the "What the full version
does" section). All use `as_of_date: 2026-11-24` and the default config unless the table says otherwise.

| Folder | Config | What it tests |
|---|---|---|
| 01_all_flags | default | Every check flags |
| 02_all_pass | default | Every check passes |
| 03_pick_by_id | default | Deal found by ID in a multi-row file |
| 04_pick_by_name | default | Deal found by name, case and spacing ignored |
| 05_closed_stage | default | Closed deal: deal block only, no checks |
| 06_exactly_at_limits | default | Values exactly at a limit pass |
| 07_just_past_limits | default | Values one past a limit flag |
| 08_singular_forms | default | `1 day`, `1 contact` wording |
| 09_unreadable_values | default | Unreadable date and number: checks skipped |
| 10_blank_values | default | Blank values: flags and skips |
| 11_date_formats_mdy | default | Slash dates read as month first |
| 12_date_formats_dmy | `slash_date_order: DMY` | Slash dates read as day first |
| 13_month_names | default | Dates written with month names |
| 14_no_required_fields | `required_fields: []` | Check A skipped |
| 15_hubspot | `platform: hubspot` | HubSpot preset headers |
| 16_salesforce | `platform: salesforce` | Salesforce preset headers |
| 17_ambiguous_name | default | Name matches several rows: ask, list them |
| 18_no_match | default | No row matches: stop, no guess |
| 19_row_number | default | Deal picked by row number |
| 20_no_deal_named | default | Several rows, no deal named: ask |

`sample_data.csv` holds 40 fake deals. `sample_data_expected_output.md` is the report for deal `S-018`.

Notes:

- The HubSpot and Salesforce header names in the presets are unverified. Check them against a real
  export before relying on them.
- Cases 17, 18 and 20 expect a question or a stop message, not a report.
