# Examples

These are the regression tests for the skill. Rerun all of them after any edit to `SKILL.md`. Each
folder has an input (`input.md` for notes, `input.csv` for an export, or both) and an
`expected_output.md` (the report only, without the closing sentences or the "What the full version does"
section). All use `as_of_date: 2026-11-24`.

| Folder | Config | What it tests |
|---|---|---|
| 01_notes_only | default | Notes with every key but the export key. No export, so `deal_types_seen` is listed |
| 02_conflicts | default | Two documents give different change approval and deal type lists, so both are left blank and shown side by side. Everything they agree on is kept |
| 03_hubspot_export | `platform: hubspot` | CSV with no systems or rules, so only `deal_types_seen` is filled. Case-only merge listed under "Does not match" |
| 04_salesforce_export | `platform: salesforce` | Salesforce `Type` column. Blank cell skipped and listed |
| 05_systems_conflict | default | Two documents name different systems. `systems_in_use` left blank and both statements shown. The other values appear once and are kept |
| 06_notes_plus_export | `platform: salesforce` | Notes plus an export. Notes kept, an export deal type no note names shown under "Does not match" |
| 07_no_rules_invented | default | Notes say the policy, the runbook and the approvals are written down elsewhere but do not state them. Every key stays blank and nothing is made up |
| 08_salesforce_case_and_blank | `platform: salesforce` | Lowercase header matched ignoring case. Two case-only merges and two blank cells, written with the header as it appears in the file |

Notes:

- The preset header names are unverified. Check them against a real export before relying on them.
- Company names, people and values are fake.
