# Examples

These are the regression tests for the skill. Rerun all of them after any edit to `SKILL.md`. Each
folder has an input (`input.md` for notes, `input.csv` for an export) and an `expected_output.md`
(the report only, without the closing sentences or the "What the full version does" section). All use
`as_of_date: 2026-11-24`.

| Folder | Config | What it tests |
|---|---|---|
| 01_notes_only | default | Notes with an ordered stage list, stale rule, bands, sources, owners, one definition and a fiscal year. Four definitions left blank |
| 02_conflicts | default | Two stage lists and two stale thresholds leave those keys blank. Overlapping bands kept. Case-only spellings merged |
| 03_hubspot_export | `platform: hubspot` | CSV with no stated order, so stages go to `stages_seen_unordered`. Blank cells skipped and listed. Case-only merge |
| 04_salesforce_export | `platform: salesforce` | Salesforce headers. Values copied as written |
| 05_marketo_export | `platform: marketo` | No stage column, so `stages` is just listed as missing |
| 06_pardot_export | `platform: pardot` | Pardot headers |

Notes:

- The preset header names are unverified. Check them against a real export before relying on them.
- Company names, people and values are fake.
