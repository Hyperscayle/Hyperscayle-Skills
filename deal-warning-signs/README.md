# Deal Warning Signs

> **Goal:** Flags common warning signs on open deals.

Most deals that slip show it early. One contact on a late stage deal. No next step written down.
No meeting in a month. A close date two weeks out on a deal that has not been scoped. None of these
mean a deal is lost, and all of them mean someone should open it.

Deal Warning Signs is a free Claude skill from [Hyperscayle](https://hyperscayle.com). Hand Claude a
deal export and get back which open deals show warning signs, grouped by owner.

## What it does

It runs five checks on every open deal:

| Check | Flags a deal when |
|---|---|
| A. Late stage with too few contacts | It is late stage and has fewer than 2 contacts linked |
| B. No next step | The next step field is blank |
| C. No recent meeting | It is late stage and its last meeting was more than 21 days ago, or there is none |
| D. Close date too near for the stage | It closes within 14 days but is not yet late stage |
| E. Deal far above the typical size | The amount is more than 3 times the median open deal |

You choose which stage counts as late stage. All the numbers (2, 21, 14 and 3) are in CONFIG. They are
placeholders. Set your own.

These are signs in the data. The skill does not say how likely a deal is to close, and it does not
score or rank deals. It guesses nothing: a value it cannot read goes into a "Rows that need a look"
table, and only the check that needs it is skipped.

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/deal-warning-signs/
```

Then drop an export into a chat and ask: "Which of our open deals look risky?"

## Get your data out

You need an export of open deals with an owner, stage, amount, close date, a count of linked contacts,
the next step, and the date of the last meeting. The contact count, next step and last meeting date are
custom fields in many accounts, so add them to the export.

### HubSpot
1. Go to **CRM > Deals** and open the view you want to check.
2. Click **Edit columns** and add: Deal Name, Deal owner, Deal Stage, Amount, Close Date, Number of
   Associated Contacts, Next Step and your last meeting date field.
3. Click **Export**, choose **CSV**.

### Salesforce
1. Go to **Reports**, click **New Report**, and choose **Opportunities**.
2. Add Opportunity Name, Opportunity Owner, Stage, Amount, Close Date and Next Step, plus a contact
   count and a last meeting date (usually a roll-up or custom field).
3. Click **Export**, choose **Details Only**, and pick **CSV**.

Marketo and Pardot are not covered here, because deals live in the CRM.

Set `platform` in CONFIG to `hubspot` or `salesforce` to load the usual column names for that tool.
The presets are starting points. They have not been checked against a live account, and your stage
names will differ, so expect to edit them. Using something else? Any CSV works. Update the stages and
column names in CONFIG.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls everything:

- **columns**: the header names in your export
- **stages** and **late_stage_from**: your open stages in order, and where late stage begins
- **closed_stages**: the stages that should be skipped
- **thresholds**: the contact minimum, meeting age, near close window and size multiple
- **dates**: the date the checks treat as today, and how to read dates like 03/04/2026

## Sample output

From `examples/01_each_check` (trimmed):

```
Median open deal: 39,000

### Dana Cole (3 of 4 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Birch Expansion | Negotiation | A: 1 contact |
| Cedar Platform | Proposal | B: no next step |
| Knoll Add-on | Discovery | D: closes in 14 days, still in Discovery |

### Fay Reed (2 of 4 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Hill Annual | Proposal | E: 6.4 times the median open deal |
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
