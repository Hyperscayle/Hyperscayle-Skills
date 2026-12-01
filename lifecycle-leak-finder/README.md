# Lifecycle Leak Finder

> **Goal:** Finds lifecycle stage problems.

A lead that stalls in one stage, skips a stage, or slides backwards quietly breaks your funnel
reports. Every conversion rate and speed number you show leadership depends on those stage dates
being right.

Lifecycle Leak Finder is a free Claude skill from [Hyperscayle](https://hyperscayle.com).
Hand Claude a contact or lead export and get back a clear list of what needs fixing, grouped by owner.

## What it does

It runs five checks on every open record:

| Check | Flags a record when |
|---|---|
| A. Stuck in stage | It has sat in its current stage for 30 days or more |
| B. Missing entry date | The date it entered its current stage is blank |
| C. Skipped stage | A stage before its current one has no date |
| D. Dates out of order | A stage is dated before an earlier stage |
| E. Moved backwards | Its current stage is earlier than a stage it already reached |

Closed records (like Customer and Disqualified) are skipped. Values it cannot read, like `TBD` in a
date field, go in a separate "Rows that need a look" list instead of being guessed. Every result is
a simple pass or flag.

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/lifecycle-leak-finder/
```

Then drop an export into a chat and ask: "Find where my leads are getting stuck."

## Get your data out

The skill needs one row per record, with the current stage and one date column per stage showing
when the record entered it.

### HubSpot
1. Go to **CRM > Contacts** and open the view you want to check.
2. Click **Edit columns** and add: Contact owner, Lifecycle Stage, and the date each stage was
   reached (HubSpot calls these "Became a Lead Date", "Became a Marketing Qualified Lead Date",
   "Became a Sales Qualified Lead Date" and "Became an Opportunity Date").
3. Click **Export**, choose **CSV**, and share the file.

### Salesforce
1. Go to **Reports**, click **New Report**, and choose **Leads** (or **Contacts**).
2. Add the owner, the status or stage field, and a date for each stage you track.
3. Salesforce has no standard "date entered stage" field. If your org does not store these, use a
   custom date field, or ask your admin for a field history report.
4. Click **Export**, choose **Details Only**, and pick **CSV**.

### Marketo
1. Go to **Lead Database**, open a smart list of the people you want to check, and click **Export**.
2. Include the lead owner, your lead status field, and one date field per stage.
3. Marketo has no built-in "date entered stage" fields. Create date fields and have a smart
   campaign fill them when a person reaches each stage. Until you do, the skill will flag missing
   dates.
4. Set `platform: "marketo"` in CONFIG and rename the date columns in the preset to your fields.

### Pardot
1. Go to **Prospects**, open a list of the prospects you want to check, and click **Export**.
2. Include the assigned user, your status field, and one date field per stage.
3. Pardot has no built-in "date entered stage" fields either. Use custom date fields that an
   automation fills in, or ask your admin what you already track.
4. Set `platform: "pardot"` in CONFIG and rename the date columns in the preset to your fields.

### Which preset to use
Set `platform` in CONFIG to `hubspot`, `salesforce`, `marketo` or `pardot`. Each preset holds the
usual column names and stages for that tool. If your export uses different headers, leave
`platform` blank and edit `columns` and `stages` instead. The Salesforce, Marketo and Pardot
presets are starting points. They have not been checked against a live account, so expect to
rename columns.

Using another CRM or marketing tool? Any CSV works. Update the column names and stage list in CONFIG.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls everything:

- **columns**: the header names for record name, owner and stage
- **stages**: your stages in order, each with the name of its date column
- **closed_stages**: stages to skip (defaults: Customer, Disqualified)
- **thresholds**: days in a stage before a record counts as stuck (30)
- **dates**: the "as of" date for the checks (blank means today) and how to read dates like 03/04/2026

The default stages are Lead, Marketing Qualified, Sales Qualified and Opportunity. Rename them or
add your own, as long as the list runs earliest to latest.

## Sample output

From `examples/01_each_check`, run as of 2026-11-24 (trimmed):

```
**Summary**
- Rows in file: 14
- Closed records skipped: 2
- Open records reviewed: 12
- Records flagged: 7
- Rows that need a look: 0

### Dana Cole (3 of 4 open records flagged)
| Record | Stage | Failed checks |
|---|---|---|
| Acme Alpha | Lead | A: 84 days in Lead |
| Cedar Gamma | Lead | A: 30 days in Lead |
| Hotel Hawk | Lead | A: 54 days in Lead; E: now Lead, reached Marketing Qualified |
```

All names in the sample data are made up.

## Testing after edits

`examples/` holds small CSVs with the exact report each one should produce. After you change
`SKILL.md`, run each one with `as_of_date: "2026-11-24"` and compare. See `examples/README.md`.

## Want this running every week?

This starter gives you a snapshot when you ask for one. Scaylr's AI agents for RevOps keep your
CRM data clean on a schedule.

[See Scaylr AI agents for RevOps](https://hyperscayle.com/what-we-do/scaylr-ai-agents-for-revops)

## License

[CC BY 4.0](LICENSE). Use it, change it, share it, even commercially. Just credit Hyperscayle
and link back here.
