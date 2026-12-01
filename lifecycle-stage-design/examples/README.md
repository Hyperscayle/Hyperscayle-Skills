# Examples

These are the regression tests for the skill. Rerun all of them after any edit to `SKILL.md`. Each
folder has an input (`input.md` for notes, `input.csv` for an export) and an `expected_output.md`
(the report only, without the closing sentences or the "What the full version does" section). All use
`as_of_date: 2026-11-24`.

| Folder | Config | What it tests |
|---|---|---|
| 01_notes_only | default | Notes with an ordered stage list, owners, entry and exit rules, backward moves and disqualified handling. Blank stage fields listed as `stages.<name>.<field>`. Recycle path left blank |
| 02_conflicts | default | Two sources give different MQL definitions and different recycle rules, so those are left blank and shown side by side. Everything they agree on is kept |
| 03_hubspot_export | `platform: hubspot` | CSV with no stated order, so stages go to `stages_seen_unordered`. Blank cell skipped and listed. Case-only merge |
| 04_salesforce_export | `platform: salesforce` | Salesforce `Status` column. Values copied as written |
| 05_marketo_export | `platform: marketo` | Marketo `Lead Status` column |
| 06_pardot_export | `platform: pardot` | Pardot `Status` column |
| 07_order_conflict | default | Two stage orders that differ. `stages` left blank and both orders shown |
| 08_notes_and_export | `platform: hubspot` | Notes with an ordered list plus an export. Notes list kept, an export value not in the notes shown under "Does not match" |

Notes:

- The preset header names are unverified. Check them against a real export before relying on them.
- Company names, people and values are fake.
