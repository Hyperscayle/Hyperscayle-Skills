# Attribution Completeness Check

> **Goal:** Checks how complete source attribution is on records.

A free Claude skill from Hyperscayle. Give it a contact, lead or company export and it tells you how
complete your source attribution is: which records have no source, which carry a placeholder like
`Unknown`, which have a source but no campaign or medium detail, and which use a source your team
never approved. It reads the export. It fills nothing in, changes nothing in your CRM and gives no
scores.

## What it does

Five checks, plain pass or flag.

| Check | What it flags |
|---|---|
| A. No source | The source field is blank |
| B. Placeholder source | The source is `Unknown`, `Other`, `N/A` or another value that means nothing |
| C. Missing detail | A record has a source but a detail field (campaign, medium, drill-down) is empty |
| D. Source not on allowed list | The source is not one your team agreed to use |
| E. Low source coverage | Fewer than 90% of records carry a usable source (file-level) |

C and D are skipped, and the report says so, when you do not set detail fields or an allowed list.

## Install

- **Claude.ai or Claude desktop:** zip this folder, then go to Settings > Capabilities > Skills and
  upload it.
- **Claude Code:** copy this folder to `~/.claude/skills/attribution-completeness-check/` (all
  projects) or `.claude/skills/attribution-completeness-check/` (one project).

## Get your export

You need a record ID (or name or email) column and a source column. Detail columns are optional.

- **HubSpot:** Contacts or Companies > filter the list > Export. Pick `Record ID`, `Original Source`
  and the drill-down columns. Use the `hubspot_contacts` or `hubspot_companies` preset.
- **Salesforce:** build a Lead or Contact report with ID, Lead Source and Campaign, then Export >
  Details Only > CSV. Use `salesforce_leads` or `salesforce_contacts`.
- **Marketo:** Lead Database > select leads > Export Leads. Add Original Source Type, Original Source
  Info and Acquisition Program. Use `marketo_leads`.
- **Pardot:** Prospects > Export. Include Source, Campaign and Medium. Use `pardot_prospects`.

## Which preset to use

| Your export | `platform` value |
|---|---|
| HubSpot contacts | `hubspot_contacts` |
| HubSpot companies | `hubspot_companies` |
| Salesforce leads | `salesforce_leads` |
| Salesforce contacts | `salesforce_contacts` |
| Marketo leads | `marketo_leads` |
| Pardot prospects | `pardot_prospects` |

Presets are starting points. If your export uses different header names, rename the columns in CONFIG.

## Adjust the config

Open `SKILL.md` and edit the CONFIG block at the top.

- `columns`: the record and source columns.
- `detail_fields`: columns that add detail to the source. Empty list skips check C.
- `allowed_sources`: your approved source list. Empty list skips check D.
- `placeholder_values`: values that mean "nothing here".
- `min_source_percent`: the coverage limit for check E.

## Sample output

```
**Summary**
- Records in file: 40
- Records checked: 39
- Records flagged: 27

| Check | Count |
|---|---|
| A. No source | 4 |
| B. Placeholder source | 8 |
| C. Missing detail | 10 |
| D. Source not on allowed list | 5 |
| E. Low source coverage | 1 |

| Records with a usable source | 27 | 39 | 69% | Flag |
```

Try it on `sample_data.csv`. The full report is in `examples/sample_data_expected_output.md`.

## Testing after edits

The folders under `examples/` are the regression tests. Rerun all of them after any edit to
`SKILL.md` and compare with each `expected_output.md`.

## Want this running every month?

This starter gives you a one-time snapshot. Scaylr's AI agents for RevOps keep your CRM data clean on
a schedule, so problems get caught while they are still small.

See how it works: https://hyperscayle.com/what-we-do/scaylr-ai-agents-for-revops

## License

CC BY 4.0. Use it, change it, share it, and credit Hyperscayle. See `LICENSE`.
