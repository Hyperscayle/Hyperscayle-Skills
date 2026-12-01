# Single Deal Inspection

> **Goal:** Inspects one named deal.

A free Claude skill from Hyperscayle. Give it a deal export and the name or ID of one deal. It checks
that deal alone and shows its own values next to each result: required fields, close date, next step,
contacts and time in the current stage. It reads the export. It compares nothing with other deals,
changes nothing in your CRM and gives no scores or forecasts.

## What it does

Five checks, plain pass or flag.

| Check | What it flags |
|---|---|
| A. Required fields | Any column you list as required is blank (owner and amount by default) |
| B. Close date | The close date is blank or already in the past |
| C. Next step | The next step is blank |
| D. Contacts | The deal has fewer than 2 linked contacts |
| E. Time in stage | The deal has been in its current stage more than 30 days |

A deal in a closed stage is shown but not checked. A check that cannot run (an unreadable date, a
missing contact count) shows `Skipped` and is named in the summary.

## Install

- **Claude.ai or Claude desktop:** zip this folder, then go to Settings > Capabilities > Skills and
  upload it.
- **Claude Code:** copy this folder to `~/.claude/skills/single-deal-inspection/` (all projects) or
  `.claude/skills/single-deal-inspection/` (one project).

## Get your export

You need a deal ID and deal name column, plus the columns for the five checks. Stage entry date and
contact count are often custom fields, so check that they are in the export.

- **HubSpot:** Deals > filter the list > Export. Pick `Record ID`, `Deal Name`, `Deal owner`,
  `Deal Stage`, `Amount`, `Close Date`, `Number of Associated Contacts`, `Next Step` and
  `Date entered current deal stage`. Use the `hubspot` preset.
- **Salesforce:** build an Opportunities report with Opportunity ID, Opportunity Name, Opportunity
  Owner, Stage, Amount, Close Date, Contact Count, Next Step and Last Stage Change Date, then
  Export > Details Only > CSV. Use the `salesforce` preset.

Then tell Claude which deal to look at, by ID or by name. A file with a single deal needs no name.

## Which preset to use

| Your export | `platform` value |
|---|---|
| HubSpot deals | `hubspot` |
| Salesforce opportunities | `salesforce` |

Presets are starting points. If your export uses different header names, rename the columns in CONFIG.
Marketo and Pardot are not covered: deals live in the CRM.

## Adjust the config

Open `SKILL.md` and edit the CONFIG block at the top.

- `columns`: the deal ID, name, owner, stage, amount, close date, contact count, next step and stage
  entry date columns.
- `required_fields`: columns that must not be blank. Empty list skips check A.
- `closed_stages`: stages that are not inspected.
- `thresholds`: the minimum contact count and the stage day limit. These are placeholders, not
  benchmarks.
- `dates`: `as_of_date` sets "today" (blank means the real date), and `slash_date_order` says how to
  read `03/04/2026`.

## Sample output

```
**Summary**
- Checks run: 5
- Checks flagged: 3
- Checks skipped: None

| Check | Result | Detail |
|---|---|---|
| A. Required fields filled in | Flag | Blank: Amount |
| B. Close date | Pass | Closes in 9 days |
| C. Next step | Flag | No next step recorded |
| D. Fewer than 2 contacts | Pass | 2 contacts |
| E. Over 30 days in stage | Flag | 56 days in this stage, limit 30 |
```

Try it on `sample_data.csv` with deal `S-018`. The full report is in
`examples/sample_data_expected_output.md`.

## Testing after edits

The folders under `examples/` are the regression tests. Rerun all of them after any edit to
`SKILL.md` and compare with each `expected_output.md`.

## Want this running every month?

This starter gives you a one-time snapshot. Scaylr's AI agents for RevOps keep your CRM data clean on
a schedule, so problems get caught while they are still small.

See how it works: https://hyperscayle.com/what-we-do/scaylr-ai-agents-for-revops

## License

CC BY 4.0. Use it, change it, share it, and credit Hyperscayle. See `LICENSE`.
