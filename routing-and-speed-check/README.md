# Routing and Speed Check

> **Goal:** Finds routing and response speed problems.

A lead that waits for an owner, or sits with an owner and never gets a first touch, is a lead
you paid for and lost. These delays rarely show up in a dashboard average. They show up as
individual records, and each one belongs to a person.

Routing and Speed Check is a free Claude skill from [Hyperscayle](https://hyperscayle.com).
Hand Claude a lead or contact export and get back a clear list of who is sitting on what, grouped
by owner.

## What it does

It runs five checks on every open record:

| Check | Flags a record when |
|---|---|
| A. No owner | It has no owner and is more than 1 day old |
| B. Slow to assign | It took more than 1 day to get its current owner |
| C. No first touch | Nobody has touched it and it is more than 2 days old |
| D. Slow first touch | The first touch came more than 2 days after it was created |
| E. Bounced between owners | It has changed owner more than 2 times |

Closed records (converted, disqualified and so on) are skipped. Speed is measured in whole calendar
days, so the export only needs dates. The thresholds are in CONFIG, and you can change them.

Blank values are not guessed. A date it cannot read goes into a "Rows that need a look" table, and
only the checks that need that date are skipped.

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/routing-and-speed-check/
```

Then drop an export into a chat and ask: "Are we routing and following up on leads fast enough?"

## Get your data out

You need an export of leads or contacts with an owner, a create date, the date the current owner was
assigned, and the date of the first touch. Most CRMs do not track the last two out of the box, so
you may need a custom date field for each, and an optional count of owner changes.

### HubSpot
1. Go to **CRM > Contacts** and open the view you want to check.
2. Click **Edit columns** and add: Email, Contact owner, Lead Status, Create Date, Owner Assigned Date,
   and your first touch date and owner change count fields.
3. Click **Export**, choose **CSV**.

### Salesforce
1. Go to **Reports**, click **New Report**, and choose **Leads**.
2. Add Full Name, Lead Owner, Status, Created Date, and your assigned date, first activity date and
   owner change count fields.
3. Click **Export**, choose **Details Only**, and pick **CSV**.

### Marketo
1. Go to **Lead Database**, open a smart list, and click **Export**.
2. Include Email Address, lead owner, lead status, created at, and your assigned date, first touch
   date and owner change count fields.

### Pardot
1. Go to **Prospects**, open a list, and click **Export**.
2. Include email, assigned user, status, created at, and your assigned at, first touch and owner
   change count fields.

Set `platform` in CONFIG to `hubspot`, `salesforce`, `marketo` or `pardot` to load the usual column
names for that tool. The presets are starting points. They have not been checked against a live
account, and the assigned date, first touch date and owner change count are usually custom fields, so
expect to rename them. Using something else? Any CSV works. Update the column names in CONFIG.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls everything:

- **columns**: the header names in your export. Leave `owner_change_count` blank to skip check E
- **closed_statuses**: the statuses that should be skipped
- **thresholds**: how many days before A to D flag, and how many owner changes before E flags
- **dates**: the date the checks treat as today, and how to read dates like 03/04/2026

## Sample output

From `examples/01_each_check` (trimmed):

```
**Summary**
- Rows in file: 13
- Closed records skipped: 2
- Open records reviewed: 11
- Records flagged: 7

### Dana Cole (2 of 4 open records flagged)
| Record | Status | Failed checks |
|---|---|---|
| Ben Ortiz | New | B: assigned after 4 days |
| Lee Ward | New | C: no first touch after 3 days |

### (No owner) (1 of 2 open records flagged)
| Record | Status | Failed checks |
|---|---|---|
| Cara Singh | New | A: no owner after 9 days; C: no first touch after 9 days |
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
