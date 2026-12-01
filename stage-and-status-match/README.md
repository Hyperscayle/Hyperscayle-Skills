# Stage and Status Match

> **Goal:** Finds records whose status does not fit their stage.

When a record's stage says one thing and its status says another, reports disagree and nobody
knows which field to trust. A deal sitting in Prospecting with a status of Won, or a Closed Won
deal with no closed date, is a data problem waiting to reach the forecast.

Stage and Status Match is a free Claude skill from [Hyperscayle](https://hyperscayle.com).
Hand Claude an export and get back a clear list of records where stage and status disagree,
grouped by owner.

## What it does

It runs three checks on every record that has a stage and a status:

| Check | Flags a record when |
|---|---|
| A. Status does not fit the stage | The status is not one your stage list allows for that stage |
| B. Closed status with no closed date | The status is Won or Lost and the closed date is blank |
| C. Open status with a closed date | The status is not Won or Lost and a closed date is filled in |

Records with a blank stage or status are listed as "not checked", not guessed at. Values it cannot
read, like `TBD` in a date field or a stage that is not in your list, go in a separate "Rows that
need a look" list. Every result is a simple pass or flag.

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/stage-and-status-match/
```

Then drop an export into a chat and ask: "Check whether stage and status agree."

## Get your data out

The skill needs one row per record, with the owner, the stage and the status. A closed date is
optional and switches on checks B and C.

### HubSpot
1. Go to **CRM > Contacts** and open the view you want to check.
2. Click **Edit columns** and add: Email, Contact owner, Lifecycle Stage and Lead Status.
3. Click **Export**, choose **CSV**, and share the file.

### Salesforce
1. Go to **Reports**, click **New Report**, and choose **Opportunities**.
2. Add Opportunity Name, Opportunity Owner, Stage and Forecast Category.
3. Click **Export**, choose **Details Only**, and pick **CSV**.

### Marketo
1. Go to **Lead Database**, open a smart list of the people you want to check, and click **Export**.
2. Include the email address, lead owner, lifecycle stage and lead status.
3. Marketo has no fixed names for these. Use the fields your team actually uses.

### Pardot
1. Go to **Prospects**, open a list of the prospects you want to check, and click **Export**.
2. Include the email, assigned user, lifecycle stage and lead status.
3. Use whichever custom fields your team keeps these in.

### Which preset to use
Set `platform` in CONFIG to `hubspot`, `salesforce`, `marketo` or `pardot`. Each preset holds the
usual column names, stages and allowed statuses for that tool. The presets run check A only, since
contact and lead exports rarely carry a closed date. If your export uses different headers, leave
`platform` blank and edit `columns` and `stages` instead. All four presets are starting points.
They have not been checked against a live account, so expect to rename columns.

Using another CRM or marketing tool? Any CSV works. Update the column names and stage list in CONFIG.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls everything:

- **columns**: the header names for record name, owner, stage, status and closed date
- **stages**: each stage and the statuses allowed for it
- **closed_statuses**: statuses that count as closed (defaults: Won, Lost)
- **dates**: how to read dates like 03/04/2026 (`MDY` or `DMY`)

The default stages are Prospecting, Qualified, Proposal, Negotiation, Closed Won and Closed Lost.
Rename them or add your own. Each one needs a list of statuses that make sense for it. A stage
you leave out of the list is not guessed at. It goes in "Rows that need a look".

## Sample output

From `examples/01_each_check`, trimmed:

```
**Summary**
- Rows in file: 12
- Records checked: 12
- Records flagged: 5
- Rows that need a look: 0

### Kim Roy (3 of 4 checked records flagged)
| Record | Stage | Status | Failed checks |
|---|---|---|---|
| Delta Upgrade | Closed Won | Won | B: status Won has no closed date |
| Elm Add-on | Qualified | Open | C: status Open has a closed date |
| Fir Bundle | Prospecting | Lost | A: status Lost does not fit Prospecting; B: status Lost has no closed date |
```

All names in the sample data are made up.

## Testing after edits

`examples/` holds small CSVs with the exact report each one should produce. After you change
`SKILL.md`, run each one and compare. See `examples/README.md`.

## Want this running every month?

This starter gives you a snapshot when you ask for one. Scaylr's AI agents for RevOps keep your
CRM data clean on a schedule.

[See Scaylr AI agents for RevOps](https://hyperscayle.com/what-we-do/scaylr-ai-agents-for-revops)

## License

[CC BY 4.0](LICENSE). Use it, change it, share it, even commercially. Just credit Hyperscayle
and link back here.
