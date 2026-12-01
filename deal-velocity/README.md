# Deal Velocity

> **Goal:** Flags deals stuck in a stage or open too long.

Deals rarely die in one dramatic moment. They sit. A deal that spends five weeks in Proposal is
telling you something, and a pipeline report that only shows the stage name will not say it.

Deal Velocity is a free Claude skill from [Hyperscayle](https://hyperscayle.com). Hand Claude a
deal export with a date for each stage and get back which deals are stalling and where, grouped by
owner.

## What it does

It runs five checks on every open deal:

| Check | Flags a deal when |
|---|---|
| A. Stuck in current stage | It has been in its current stage longer than the limit you set for that stage |
| B. Open too long | It has been open more than 90 days (you can change this) |
| C. Slow earlier stage | A stage it already passed took longer than that stage's limit |
| D. Dates out of order | A later stage is dated before an earlier one, so the durations cannot be trusted |
| E. Missing entry date for current stage | It is in a stage but has no date for entering it |

It also shows the average and longest days spent in each completed stage, next to the limit, so you
can see which stage is slow before you look at single deals.

Closed deals are skipped. The day limits that ship in the file are placeholders. Set limits that
are true for your sales cycle. The skill reports what the dates show. It does not predict whether a
deal will close.

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/deal-velocity/
```

Then drop an export into a chat and ask: "Which of our deals are stalling?"

## Get your data out

You need an export of open and closed deals with an owner, the current stage, and the date each deal
entered each stage.

### HubSpot
1. Go to **CRM > Deals** and open the view you want to check.
2. Click **Edit columns** and add: Deal Name, Deal owner, Deal Stage, and one "Date entered" column
   for each stage in your pipeline.
3. Click **Export**, choose **CSV**.

### Salesforce
1. Go to **Reports**, click **New Report**, and choose **Opportunities**.
2. Add Opportunity Name, Opportunity Owner and Stage. Stage entry dates are usually custom fields
   (or built from a stage history report), so add one date field for each stage.
3. Click **Export**, choose **Details Only**, and pick **CSV**.

Marketo and Pardot are not covered here, because deals live in the CRM.

Set `platform` in CONFIG to `hubspot` or `salesforce` to load the usual column names for that tool.
The presets are starting points. They have not been checked against a live account, and your stage
names will differ, so expect to edit them. Using something else? Any CSV works. Update the stages and
column names in CONFIG.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls everything:

- **stages**: your pipeline in order, each with a date column and the most days a deal should spend there
- **closed_stages**: the stages that should be skipped
- **thresholds**: how many days open is too long
- **dates**: the date the checks treat as today, and how to read dates like 03/04/2026

## Sample output

From `sample_data.csv` (trimmed):

```
**Days in each completed stage**
| Stage | Deals measured | Average days | Longest | Limit |
|---|---|---|---|---|
| Qualified | 26 | 14 | 26 | 14 |
| Discovery | 10 | 15 | 26 | 21 |

### Gus Lane (8 of 9 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Delta Upgrade | Discovery | C: Qualified took 24 days |
| Dune Upgrade | Discovery | A: 33 days in Discovery; C: Qualified took 18 days |
```

All names in the sample data are made up.

## Testing after edits

`examples/` holds small CSVs with the exact report each one should produce. After you change
`SKILL.md`, run each one and compare. See `examples/README.md`.

## Want this running every week?

This starter gives you a snapshot when you ask for one. Scaylr's AI agents for RevOps keep your
CRM data clean on a schedule.

[See Scaylr AI agents for RevOps](https://hyperscayle.com/what-we-do/scaylr-ai-agents-for-revops)

## License

[CC BY 4.0](LICENSE). Use it, change it, share it, even commercially. Just credit Hyperscayle
and link back here.
