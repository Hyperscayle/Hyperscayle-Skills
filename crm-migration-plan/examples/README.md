# Examples

These are the regression tests for the skill. Rerun all of them after any edit to `SKILL.md`. Each
folder has an input (`input.md` for notes, `input.csv` for an export) and an `expected_output.md`
(the report only, without the closing sentences or the "What the full version does" section). All use
`as_of_date: 2026-11-24`.

| Folder | Config | What it tests |
|---|---|---|
| 01_notes_only | default | Notes with three objects, a cutover date and a validation statement. An object with no owner is listed as `objects.<name>.owner`. No rollback is stated, so it is listed |
| 02_conflicts | default | Two documents give different cutover dates and different rollback statements, so both are left blank and shown side by side. Everything they agree on is kept |
| 03_hubspot_export | `platform: hubspot` | CSV with no plan, so only `record_types_seen` is filled. Case-only merge listed under "Does not match" |
| 04_salesforce_export | `platform: salesforce` | Salesforce `Record Type` column. Blank cell skipped and listed |
| 05_marketo_export | `platform: marketo` | Marketo `Person Type` column |
| 06_pardot_export | `platform: pardot` | Pardot `Prospect Type` column. The header is matched ignoring case |
| 07_object_list_conflict | default | Two documents list different objects. `objects` left blank and both lists shown. The cutover date and rollback each appear once and are kept |
| 08_notes_plus_export | `platform: salesforce` | Notes plus an export. Notes kept, an export record type no note mentions shown under "Does not match" |

Notes:

- The preset header names are unverified. Check them against a real export before relying on them.
- Company names, people and values are fake.
