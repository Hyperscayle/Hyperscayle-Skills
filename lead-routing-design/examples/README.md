# Examples

These are the regression tests for the skill. Rerun all of them after any edit to `SKILL.md`. Each
folder has an input (`input.md` for notes, `input.csv` for an export) and an `expected_output.md`
(the report only, without the closing sentences or the "What the full version does" section). All use
`as_of_date: 2026-11-24`.

| Folder | Config | What it tests |
|---|---|---|
| 01_notes_only | default | Notes with four ordered rules, a default owner, a reassignment rule and unassigned handling. A rule with no stated method is listed as `rules.<name>.method` |
| 02_conflicts | default | Two sources disagree on one rule's method and on the default owner, so those are left blank and shown side by side. Everything they agree on is kept |
| 03_hubspot_export | `platform: hubspot` | CSV with no rules, so `rules` stays empty and `owners_seen` is filled. Blank cell skipped and listed. Case-only merge |
| 04_salesforce_export | `platform: salesforce` | Salesforce `Lead Owner` column. A queue name is copied as written |
| 05_marketo_export | `platform: marketo` | Marketo `Lead Owner` column. Two blank cells skipped and listed |
| 06_pardot_export | `platform: pardot` | Pardot `Assigned To` column. Other columns are ignored |
| 07_order_conflict | default | Two rule orders that differ. `rules` left blank and both orders shown. The agreed default owner is kept |
| 08_notes_and_export | `platform: hubspot` | Notes with ordered rules plus an export. Notes kept, an export owner no note mentions shown under "Does not match" |

Notes:

- The preset header names are unverified. Check them against a real export before relying on them.
- Company names, people and values are fake.
