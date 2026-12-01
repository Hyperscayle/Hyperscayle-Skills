# Pipeline Coverage and Pacing

> **Goal:** Checks pipeline coverage and pacing against your targets.

"Do we have enough pipeline?" usually gets answered with one team number. That number hides the
owner with a third of what they need, the quarter held up by one big deal, and the deals nobody can
count because they have no amount or a close date from last month.

Pipeline Coverage and Pacing is a free Claude skill from [Hyperscayle](https://hyperscayle.com).
Hand Claude a deal export and your targets and get back a coverage and pacing row for the team and
for every owner.

## What it does

It lines each owner's open pipeline up against the target they still have to close, and checks it
five ways:

| Check | Flags an owner when |
|---|---|
| A. Coverage below the minimum | Open pipeline is less than 3 times what is left to close |
| B. Behind pace | Closed business is below 80% of a straight line to target for this point in the period |
| C. One deal over the limit | One open deal is more than 40% of the owner's open pipeline |
| D. Back loaded | More than 60% of open pipeline closes in the last 14 days of the period |
| E. Open deals that could not be counted | Open deals have a blank amount, no close date or a close date that has passed |

All the numbers (3 times, 80%, 40%, 60%, 14 days) are in CONFIG. They are placeholders. Set your own.
If you give no dates, the period is the calendar quarter that contains today.

You supply the targets. The skill does not invent them. It counts deal amounts as entered, so it
shows how much pipeline there is, not which deals will close. It guesses nothing: an amount or date
it cannot read goes into a "Rows that need a look" table, and that deal is left out.

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/pipeline-coverage-and-pacing/
```

Then drop an export into a chat and ask: "Do we have enough pipeline to hit target this quarter?"

## Get your data out

You need an export of open and closed won deals with an owner, stage, amount and close date. You also
need one target per owner for the period. Put them in `owner_targets` in CONFIG, or tell Claude.

### HubSpot
1. Go to **CRM > Deals** and open the view you want to check.
2. Click **Edit columns** and add: Deal Name, Deal owner, Deal Stage, Amount and Close Date.
3. Click **Export**, choose **CSV**.

### Salesforce
1. Go to **Reports**, click **New Report**, and choose **Opportunities**.
2. Add Opportunity Name, Opportunity Owner, Stage, Amount and Close Date.
3. Click **Export**, choose **Details Only**, and pick **CSV**.

Marketo and Pardot are not covered here, because deals live in the CRM.

Set `platform` in CONFIG to `hubspot` or `salesforce` to load the usual column names for that tool.
The presets are starting points. They have not been checked against a live account. Using something
else? Any CSV works. Update the column names in CONFIG.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls everything:

- **columns**: the header names in your export
- **won_stages** and **lost_stages**: which stages mean closed won and closed lost. Anything else is open
- **period**: the first and last day to measure. Blank means the current calendar quarter
- **owner_targets**: what each owner should close in the period
- **thresholds**: the coverage minimum, pace percent, single deal limit and back load window
- **dates**: the date the checks treat as today, and how to read dates like 03/04/2026

## Sample output

From `sample_data.csv` with the sample targets (trimmed):

```
| Owner | Target | Won so far | Remaining | Open pipeline | Coverage | Flags |
|---|---|---|---|---|---|---|
| Team | 1,200,000 | 730,000 | 470,000 | 1,860,000 | 4.0x | D: 69% of open pipeline closes in the last 14 days; E: 3 open deals not counted (1 blank amount, 1 no close date, 1 close date passed) |
| Gus Lane | 250,000 | 150,000 | 100,000 | 170,000 | 1.7x | A: coverage 1.7x, below the 3x minimum; C: Yarn Upgrade is 53% of open pipeline; D: 100% of open pipeline closes in the last 14 days |
| Hana Moss | 200,000 | 230,000 | 0 | 360,000 | Target met | E: 1 open deal not counted (1 blank amount) |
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
