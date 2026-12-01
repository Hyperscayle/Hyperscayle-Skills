# Examples

These are the regression tests for the skill. Rerun all of them after any edit to `SKILL.md`. Each
folder has an input (`input.md` for notes, `input.csv` for an export, or both) and an
`expected_output.md` (the report only, without the closing sentences or the "What the full version does"
section). All use `as_of_date: 2026-11-24`.

| Folder | Config | What it tests |
|---|---|---|
| 01_notes_only | default | Notes with a method, cadence, owner, categories and a coverage target. No period is stated, and there is no export, so both are listed |
| 02_conflicts | default | Two documents give different cadences and different coverage targets, so both are left blank and shown side by side. Everything they agree on is kept |
| 03_hubspot_export | `platform: hubspot` | CSV with no method, so only `forecast_categories_seen` is filled. Case-only merge listed under "Does not match" |
| 04_salesforce_export | `platform: salesforce` | Salesforce `Forecast Category` column. Blank cell skipped and listed |
| 05_categories_conflict | default | Two documents list different categories. `categories` left blank and both lists shown. The cadence and owner each appear once and are kept |
| 06_notes_plus_export | `platform: salesforce` | Notes plus an export. Notes kept, an export category no note mentions shown under "Does not match" |
| 07_coverage_not_calculated | default | Notes give a quota and an open pipeline amount but no target. `coverage_target` stays blank and nothing is calculated |
| 08_salesforce_case_and_blank | `platform: salesforce` | Lowercase header matched ignoring case. Case-only merge and a blank cell, written with the header as it appears in the file |

Notes:

- The preset header names are unverified. Check them against a real export before relying on them.
- Company names, people and values are fake.
