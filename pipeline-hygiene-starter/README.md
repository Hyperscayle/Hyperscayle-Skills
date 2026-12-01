# Pipeline Hygiene Starter

> **Goal:** Flags open deals with past close dates, no activity, missing fields or no contacts.

Your forecast is only as good as the deals behind it. Past close dates, deals nobody has touched
in weeks, missing amounts: they pile up quietly and make every pipeline review harder than it
needs to be.

Pipeline Hygiene Starter is a free Claude skill from [Hyperscayle](https://hyperscayle.com).
Hand Claude a deal export and get back a clear list of what needs fixing, grouped by rep.

## What it does

It runs five checks on every open deal:

| Check | Flags a deal when |
|---|---|
| A. Close date in the past | The close date has already passed |
| B. No activity in 14+ days | Nothing has been logged for 14 days or more |
| C. Missing amount or close date | Amount is blank or 0, or close date is blank |
| D. Late stage, no contacts | The deal is in a late stage with zero associated contacts |
| E. Close date moved more than 2 times | The close date keeps slipping (needs a change count column) |

Closed deals are skipped. Values it cannot read, like `TBD` in a date field, go in a separate
"Rows that need a look" list instead of being guessed. Every result is a simple pass or flag.

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this repo as a ZIP (green **Code** button, then **Download ZIP**).
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/pipeline-hygiene-starter/
```

Then drop a deal export into a chat and ask: "Audit my pipeline hygiene."

## Export your deals from HubSpot

1. Go to **CRM > Deals** and open the view you want to audit (for example, All deals).
2. Click **Edit columns** and make sure these are in the view: Deal Name, Deal owner, Deal Stage,
   Amount, Close Date, Last Activity Date, Number of Associated Contacts, Create Date.
3. Click **Export**, choose **CSV**, and export the properties in your view.
4. HubSpot emails you a download link. Share that CSV with Claude.

Check E needs a column that counts how many times each close date has changed. HubSpot does not
export one by default. If you track it in a custom property, add it to the view and set its name
in CONFIG. If not, the skill skips check E and says so in the report.

Using another CRM? Any CSV works. Update the column names in CONFIG.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls everything:

- **columns**: the header names in your export
- **closed_stages**: stages to skip (defaults: Closed Won, Closed Lost)
- **late_stages**: stages that must have a contact (defaults: Decision Maker Bought-In, Contract Sent)
- **thresholds**: days without activity (14), close date changes allowed (2), and whether a 0 amount counts as missing
- **dates**: the "as of" date for the checks (blank means today) and how to read dates like 03/04/2026

## Sample output

From `sample_deals.csv`, run as of 2026-11-24 (trimmed):

```
**Summary**
- Rows in file: 41
- Closed deals skipped: 6
- Open deals reviewed: 34
- Deals flagged: 21
- Rows that need a look: 5

**Flags by check**
| Check | Deals flagged |
|---|---|
| A. Close date in the past | 7 |
| B. No activity in 14+ days | 9 |
| C. Missing amount or close date | 5 |
| D. Late stage, no contacts | 5 |
| E. Close date moved more than 2 times | 4 |

### Priya Natarajan (4 of 7 open deals flagged)
| Deal | Stage | Failed checks |
|---|---|---|
| Kestrel Aviation Parts | Qualified To Buy | C: amount is 0 |
| Orchard Health Systems | Contract Sent | A: close date 2026-11-01; B: no activity in 70 days; D: late stage, 0 contacts; E: close date moved 5 times |
| Silverline Credit Union | Presentation Scheduled | E: close date moved 3 times |
| Summit Ridge Schools | Decision Maker Bought-In | B: no activity logged, created 140 days ago |

## Rows that need a look
| Row | Deal | Owner | Field | Value | What happened |
|---|---|---|---|---|---|
| 16 | Pinecrest Property Mgmt | Priya Natarajan | Close Date | TBD | Could not read this date. Check A skipped. |
```

The full expected report is in `examples/sample_deals_expected_output.md`. All names in the sample
data are made up.

## Testing after edits

`examples/` holds small CSVs with the exact report each one should produce. After you change
`SKILL.md`, run each one with `as_of_date: "2026-11-24"` and compare. See `examples/README.md`.

## Want this running every week?

This starter gives you a snapshot when you ask for one. Scaylr's Pipeline Hygiene agent runs
scheduled scans on your own custom rules, sends each rep their list in Slack or Microsoft
Teams, keeps scan history, and runs in your own environment.

[See Scaylr AI agents for RevOps](https://hyperscayle.com/what-we-do/scaylr-ai-agents-for-revops)

## License

[CC BY 4.0](LICENSE). Use it, change it, share it, even commercially. Just credit Hyperscayle
and link back here.
