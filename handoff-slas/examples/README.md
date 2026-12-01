# Examples

These are the regression tests for the skill. Rerun all of them after any edit to `SKILL.md`. Each
folder has an input (`input.md` for notes, `input.csv` for an export) and an `expected_output.md`
(the report only, without the closing sentences or the "What the full version does" section). All use
`as_of_date: 2026-11-24`.

| Folder | Config | What it tests |
|---|---|---|
| 01_notes_only | default | Notes with three handoffs, acceptance, rejection and escalation. A handoff with no time limit is listed as `handoffs.<name>.sla` |
| 02_conflicts | default | Two sources disagree on one handoff's time limit and on the escalation, so those are left blank and shown side by side. Everything they agree on is kept |
| 03_hubspot_export | `platform: hubspot` | CSV with no handoffs, so `handoffs` stays empty and `statuses_seen` is filled. Blank cell skipped and listed. Case-only merge |
| 04_salesforce_export | `platform: salesforce` | Salesforce `Status` column |
| 05_marketo_export | `platform: marketo` | Marketo `Lead Status` column. Two blank cells skipped and listed |
| 06_pardot_export | `platform: pardot` | Pardot `Status` column. Other columns are ignored |
| 07_list_conflict | default | Two documents list different handoffs. `handoffs` left blank and both lists shown. The agreed escalation is kept |
| 08_notes_and_export | `platform: hubspot` | Notes with handoffs plus an export. Notes kept, an export status no note mentions shown under "Does not match" |

Notes:

- The preset header names are unverified. Check them against a real export before relying on them.
- Company names, people and values are fake.
