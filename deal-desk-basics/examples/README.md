# Examples

These are the regression tests for the skill. Rerun all of them after any edit to `SKILL.md`. Each
folder has an input (`input.md` for notes, `input.csv` for an export, or both) and an
`expected_output.md` (the report only, without the closing sentences or the "What the full version does"
section). All use `as_of_date: 2026-11-24`.

| Folder | Config | What it tests |
|---|---|---|
| 01_notes_only | default | Notes with an owner, triggers, approval levels, discount rule, non-standard terms rule and turnaround. No export, so `approval_statuses_seen` is listed |
| 02_conflicts | default | Two documents give a different owner and a different discount limit, so both are left blank and shown side by side. Everything they agree on is kept |
| 03_hubspot_export | `platform: hubspot` | CSV with no rules, so only `approval_statuses_seen` is filled. Case-only merge listed under "Does not match" |
| 04_salesforce_export | `platform: salesforce` | Salesforce `Approval Status` column. Blank cell skipped and listed |
| 05_approval_conflict | default | Two documents state different approval levels. `approval_levels` left blank and both statements shown. The other values appear once and are kept |
| 06_notes_plus_export | `platform: salesforce` | Notes plus an export. Notes kept, an export status no note mentions shown under "Does not match" |
| 07_no_rules_invented | default | Notes say the triggers, approval levels, limits and reply times are written in a playbook but do not state them. They stay blank and nothing is made up |
| 08_salesforce_case_and_blank | `platform: salesforce` | Lowercase header matched ignoring case. Case-only merge and a blank cell, written with the header as it appears in the file |

Notes:

- The preset header names are unverified. Check them against a real export before relying on them.
- Company names, people and values are fake.
