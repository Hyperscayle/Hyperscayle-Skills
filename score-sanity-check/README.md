# Score Sanity Check

> **Goal:** Checks that scores match stages.

A lead score only helps if people can trust it. When a 92 sits in Prospecting, a 7 sits in Closed
Won, or half the database shares the same score, reps stop believing the number and routing,
reporting and handoffs follow suit.

Score Sanity Check is a free Claude skill from [Hyperscayle](https://hyperscayle.com). Hand Claude
an export with a score column and get back a clear list of records where the score and the stage
disagree, grouped by owner.

## What it does

It runs four checks on every record that has a readable score, plus one check on the whole file:

| Check | Flags a record when |
|---|---|
| A. High score in an early stage | The score is at or above your high threshold and the stage is one you list as early |
| B. Low score in a late stage | The score is at or below your low threshold and the stage is one you list as late |
| C. Score outside the allowed range | The score is below your minimum or above your maximum |
| D. Qualified with no qualifying action | A qualified date is filled in and the qualifying action is blank |
| E. Same score on many records | One score is shared by a large share of the file (whole file, not counted per record) |

Records with a blank score are listed as "not checked", not guessed at. Values it cannot read,
like `High` or `85%` in a score field or `TBD` in a date field, go in a separate "Rows that need a
look" list. Every result is a simple pass or flag. The skill does not rescore or rank anything.

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/score-sanity-check/
```

Then drop an export into a chat and ask: "Check whether these scores make sense."

## Get your data out

The skill needs one row per record, with the owner, the score and the stage. A qualified date and
a qualifying action are optional and switch on check D.

### HubSpot
1. Go to **CRM > Contacts** and open the view you want to check.
2. Click **Edit columns** and add: Email, Contact owner, HubSpot Score, Lifecycle Stage,
   Became a Sales Qualified Lead Date and Last Contacted.
3. Click **Export**, choose **CSV**, and share the file.

### Salesforce
1. Go to **Reports**, click **New Report**, and choose **Leads**.
2. Add Name, Lead Owner, Lead Score, Status, Qualified Date and Last Activity.
3. Click **Export**, choose **Details Only**, and pick **CSV**.

### Marketo
1. Go to **Lead Database**, open a smart list of the people you want to check, and click **Export**.
2. Include the email address, lead owner, lead score, lifecycle stage, MQL date and last
   interesting moment date.
3. Marketo has no fixed names for some of these. Use the fields your team actually uses.

### Pardot
1. Go to **Prospects**, open a list of the prospects you want to check, and click **Export**.
2. Include the email, assigned user, score and lifecycle stage.
3. Pardot exports rarely carry a qualified date. The preset skips check D.

### Which preset to use
Set `platform` in CONFIG to `hubspot`, `salesforce`, `marketo` or `pardot`. Each preset holds the
usual column names, early and late stages, and score limits for that tool. Scoring scales differ
from tool to tool, so the presets leave `high_score` and `low_score` as you set them. Check what
"high" and "low" mean in your own scoring model before you trust the thresholds. If your export
uses different headers, leave `platform` blank and edit `columns` and the stage lists instead. All
four presets are starting points. They have not been checked against a live account, so expect to
rename columns.

Using another CRM or marketing tool? Any CSV works. Update the column names and stage lists in CONFIG.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls everything:

- **columns**: the header names for record name, owner, score, stage, qualified date and
  qualifying action
- **early_stages** and **late_stages**: the stages that count as early and late
  (defaults: Lead and Prospecting are early, Negotiation and Closed Won are late)
- **high_score** and **low_score**: the thresholds for checks A and B (defaults: 80 and 20)
- **min_score** and **max_score**: the allowed range for check C (defaults: 0 and 100). Leave one
  blank to skip that side of the check.
- **shared_score**: when check E flags a file (defaults: one score on 40 percent of records, with
  at least 10 scored records)
- **dates**: how to read dates like 03/04/2026 (`MDY` or `DMY`)

A stage that is in neither list is treated as a middle stage. Nothing is flagged for it by check A
or B, and nothing is guessed.

## Sample output

From `examples/sample_data_expected_output.md`, trimmed:

```
**Summary**
- Rows in file: 30
- Records checked: 28
- Records flagged: 9
- Records not checked: 2
- Rows that need a look: 2

**E. Same score on many records:** Flagged. Score 50 is on 12 of 27 scored records (44%).

### Ana Silva (3 of 6 checked records flagged)
| Record | Stage | Score | Failed checks |
|---|---|---|---|
| Birch Labs | Prospecting | 92 | A: score 92 in early stage Prospecting |
| Dove Media | Negotiation | 18 | B: score 18 in late stage Negotiation |
| Flint Works | Lead | 64 | D: qualified with no qualifying action |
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
