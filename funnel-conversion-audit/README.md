# Funnel Conversion Audit

> **Goal:** Checks stage to stage conversion, owners against the team.

Most funnel reports give you one conversion number per stage. That number hides the person
dragging it down, the stage nobody records, and the records too young to have converted yet.

Funnel Conversion Audit is a free Claude skill from [Hyperscayle](https://hyperscayle.com).
Hand Claude an export with a date for each stage and get back where the funnel leaks, with every
owner compared to the team.

## What it does

For each step in your funnel (Lead to Marketing Qualified, and so on) it counts how many records
made it to the next stage, then runs five checks:

| Check | Flags when |
|---|---|
| A. Team conversion below the floor | The whole team converts below the floor you set for that step |
| B. Owner conversion below the floor | One owner converts below the floor |
| C. Owner well below the team | One owner is more than 20 points below the team rate |
| D. Too few records to judge | There are fewer than 5 records old enough to count, so the rate means little |
| E. Stage dates often skipped | More than 10% of records that got past a stage have no date for it |

Only records that entered a stage at least 30 days ago count toward that stage's conversion, so a
lead from last week is not counted as a failure. All the numbers (floors, 30 days, 5 records, 20
points, 10%) are in CONFIG. The floors that ship in the file are placeholders. Set your own.

It reports what it finds. It does not guess at missing dates: a row with an unreadable stage date is
left out and listed.

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/funnel-conversion-audit/
```

Then drop an export into a chat and ask: "Where does our funnel leak?"

## Get your data out

You need an export of leads, contacts or deals with an owner and the date each record entered each
stage you want to measure.

### HubSpot
1. Go to **CRM > Contacts** and open the view you want to check.
2. Click **Edit columns** and add: Contact owner, Became a Lead Date, Became a Marketing Qualified
   Lead Date, Became a Sales Qualified Lead Date and Became an Opportunity Date.
3. Click **Export**, choose **CSV**.

### Salesforce
1. Go to **Reports**, click **New Report**, and choose **Leads**.
2. Add Lead Owner, Created Date, and your own stage date fields (for example Working Date and
   Qualified Date). Stage dates other than Created Date are usually custom fields.
3. Click **Export**, choose **Details Only**, and pick **CSV**.

### Marketo
1. Go to **Lead Database**, open a smart list, and click **Export**.
2. Include lead owner and your stage date fields (for example Lead Date, MQL Date, SQL Date).

### Pardot
1. Go to **Prospects**, open a list, and click **Export**.
2. Include the assigned user and your stage date fields.

Set `platform` in CONFIG to `hubspot`, `salesforce`, `marketo` or `pardot` to load the usual column
names for that tool. The presets are starting points. They have not been checked against a live
account, and Marketo, Pardot and most Salesforce stage dates are custom fields, so expect to rename
them. Using something else? Any CSV works. Update the stages and column names in CONFIG. You can
use any number of stages, from two up.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls everything:

- **stages**: your funnel in order, each with a date column, and a conversion floor for moving on to the next stage
- **thresholds**: how old a record must be to count, how many records are needed to judge, how far below the team an owner can be, and how many skipped dates are too many
- **dates**: the date the checks treat as today, and how to read dates like 03/04/2026

## Sample output

From `sample_data.csv` (trimmed):

```
## Conversion by stage
| Transition | Records old enough | Converted | Conversion | Floor | Flags |
|---|---|---|---|---|---|
| Lead to Marketing Qualified | 66 | 37 | 56% | 20% | Pass |
| Marketing Qualified to Sales Qualified | 31 | 14 | 45% | 40% | Pass |
| Sales Qualified to Opportunity | 16 | 8 | 50% | 50% | Pass |

### Gus Lane (2 of 2 transitions flagged)
| Transition | Records old enough | Converted | Conversion | Failed checks |
|---|---|---|---|---|
| Lead to Marketing Qualified | 12 | 2 | 17% | B: below the 20% floor; C: 39 points below the team rate of 56% |
| Marketing Qualified to Sales Qualified | 2 | 0 | 0% | D: only 2 records, too few to judge |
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
