# Operating Cadence and Board Reporting

> **Goal:** Writes down your operating cadence and board reporting as you state it: operating cadence, board reporting, review meetings, report owners, metrics reported and named forecast categories, plus the forecast categories that appear in a deal export.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a document or a deal
export, and it returns one filled `operating_cadence_board_reporting` block: the operating cadence, how the
board is reported to, the review meetings, who prepares the reports, the metrics reported, the forecast
categories your material names and the forecast categories that appear in an export. It writes your cadence
and board reporting down in one place so you can see what is stated, what is missing and what disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or write meetings or metrics for you. A gap stays blank and is listed. Two places that disagree are
shown side by side, never settled for you. It is guidance for writing your cadence down, not an audit. It
sets no cadence, builds no board report, makes no forecast and does not say whether a cadence is right. Deal
names, amounts and client names in an export are not copied. Individual rep quotas, compensation and
contract terms are left out.

To write down your annual and revenue planning, use `annual-revenue-planning`. To write down your metric
definitions, use `metrics-dictionary`. To write down your shared go-to-market context, use
`shared-gtm-context`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| operating_cadence | The rhythm of reviews the material states, in its words |
| board_reporting | How and when the material says the board is reported to, in its words |
| review_meetings | Who the material says attends or takes part in the reviews, in its words |
| report_owners | Who the material says prepares or owns the reports, in its words |
| metrics_reported | What the material says the reports cover, in its words |
| forecast_categories_named | The forecast categories the material names, A to Z |
| forecast_categories_seen | The distinct values in the forecast category column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a document, or both. Or share a CSV export of your deals with a forecast category column. For
one company at a time.

**HubSpot:** export deals with the Forecast Category column.

**Salesforce:** export opportunities with the Forecast Category column.

An export only shows the categories your deals hold. It cannot show your cadence, so every key except
`forecast_categories_seen` stays blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Forecast category column |
|---|---|---|
| HubSpot deals | `hubspot` | Forecast Category |
| Salesforce opportunities | `salesforce` | Forecast Category |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your operating rhythm. Share it with sales, marketing, finance and
RevOps, so everyone works from the same written cadence.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Operating Cadence and Board Reporting: Larkfield Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

operating_cadence_board_reporting:
  operating_cadence: "Larkfield Software runs a weekly pipeline review and a monthly business review"
  board_reporting: "The board gets a report each quarter"
  report_owners: "The RevOps lead prepares the board report"
  forecast_categories_named: ["Best Case", "Commit", "Pipeline"]

## Not in the material
- forecast_categories_seen
```

## Testing after edits

The `examples/` folder holds small inputs, each with an `expected_output.md`. After any change to
`SKILL.md`, run every example and compare the report with the expected file. See
`examples/README.md` for the config each one needs.

## Want this running every month?

This starter is a one-time snapshot. Scaylr's AI agents for RevOps keep your CRM data clean on a
schedule, so problems get caught while they are still small.

See how it works: https://hyperscayle.com/what-we-do/scaylr-ai-agents-for-revops

## License

CC BY 4.0. Use it, change it, share it, and credit Hyperscayle. See `LICENSE`.
