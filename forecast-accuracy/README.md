# Forecast Accuracy

> **Goal:** Compares what each rep forecast with what closed.

Every quarter the team commits a number. Every quarter the real number lands somewhere else. Nobody
checks how far off it was, so the same reps miss the same way and the roll-up still gets trusted.

Forecast Accuracy is a free Claude skill from [Hyperscayle](https://hyperscayle.com). Hand Claude a
forecast history and get back which periods missed, grouped by owner, plus whether the team total
can be trusted.

## What it does

It compares what each owner forecast with what they closed, for every finished period:

| Check | Flags a period when |
|---|---|
| A. Actual well under forecast | Actual is more than 20% below forecast |
| B. Actual well over forecast | Actual is more than 20% above forecast |
| C. Short several periods in a row | The owner fell short by more than 20% in each of the last 3 periods |
| D. No forecast | The forecast is blank or 0, so there is nothing to compare |
| E. Team total off forecast | The team's total actual is more than 10% from the team's total forecast |

All the numbers (20%, 20%, 3 and 10%) are in CONFIG. They are placeholders. Set your own. Choose
`quarter` or `month` as the period type.

These are signs in the data. A miss can come from the forecast process as much as from the person.
The skill does not score or rank reps. It guesses nothing: a value it cannot read goes into a "Rows
that need a look" table, and only the checks that need it are skipped. The period that is still open
is skipped.

## You need a saved history

Each period's forecast must have been saved when it was made. A CRM that only shows today's forecast
cannot be checked this way. If you do not have a history yet, start saving a snapshot at the start of
each period and use this skill next quarter.

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/forecast-accuracy/
```

Then drop an export into a chat and ask: "How accurate have our forecasts been?"

## Get your data out

You need one row per owner per period with four columns: owner, period, forecast amount and actual
closed amount. Most CRMs keep forecast history in a custom report or a saved snapshot, so expect to
build this one.

### HubSpot
1. Go to **Reporting > Reports** and build a custom report from the forecast history, or from a
   snapshot you saved each period.
2. Show Owner, Period, Forecast and Closed won amount.
3. Click **Export**, choose **CSV**.

### Salesforce
1. Go to **Reports**, click **New Report**, and choose **Forecasts** if collaborative forecasting is
   on, or your own snapshot object.
2. Add Owner Name, Forecast Period, Forecast Amount and Closed Amount.
3. Click **Export**, choose **Details Only**, and pick **CSV**.

Marketo and Pardot are not covered here, because forecasts live in the CRM.

Set `platform` in CONFIG to `hubspot` or `salesforce` to load the usual column names for that tool.
The presets are starting points. They have not been checked against a live account, so expect to
rename columns. Using something else? Any CSV works. Update the column names in CONFIG.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls everything:

- **columns**: the header names in your export
- **period_type**: `quarter` or `month`
- **thresholds**: the miss limit, the beat limit, the streak length and the team limit
- **dates**: the date the checks treat as today

## Sample output

From `examples/01_each_check` (trimmed):

```
### Eli Park (3 of 3 periods flagged)
| Period | Forecast | Actual | Gap | Failed checks |
|---|---|---|---|---|
| 2026-Q1 | 90000 | 50000 | -44% | A: actual 44% below forecast |
| 2026-Q2 | 90000 | 60000 | -33% | A: actual 33% below forecast |
| 2026-Q3 | 90000 | 65000 | -28% | A: actual 28% below forecast; C: short of forecast 3 periods in a row (2026-Q1 to 2026-Q3) |
```

See `examples/sample_data_expected_output.md` for a full report. All names in the sample data are
made up.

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
