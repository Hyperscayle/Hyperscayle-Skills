# Forecast Method

> **Goal:** Writes your forecast method down in one place: how it is built, cadence, owner, period, categories and coverage target.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a planning document or
a deal export, and it returns one filled `forecast_method` block: how the forecast is built, how often it
is updated, who owns it, the forecast period, the forecast categories and the pipeline coverage target. It
writes your forecast method down in one place.

Every value comes from what you shared. It does not look anything up, guess, improve your wording, or
recommend how to forecast or what coverage to aim for. It never calculates coverage from a quota and a
pipeline number. A gap stays blank and is listed. Two places that disagree are shown side by side, never
settled for you. It is guidance for writing a method down, not an audit. It gives no scores and predicts
no number.

To measure how accurate past forecasts were, use `forecast-accuracy`. To measure coverage against quota,
use `pipeline-coverage-and-pacing`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| method | How the material says the forecast is built |
| cadence | How often the material says the forecast is updated or submitted |
| owner | The person or team the material names as owning the forecast |
| period | The forecast period the material names |
| categories | The forecast categories the material lists, in its order |
| coverage_target | The coverage target the material states, copied as written |
| forecast_categories_seen | The distinct values in the forecast category column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a planning document, or both. Or share a CSV export of deals. For one company at a time.

**HubSpot:** export deals with Forecast category.

**Salesforce:** export opportunities with Forecast Category.

An export only shows which forecast categories the deals hold. It cannot show the method, so `method`,
`cadence`, `owner`, `period`, `categories` and `coverage_target` stay blank unless your notes cover them.

## Which preset to use

| Your export looks like | Set `platform` to | Forecast category column |
|---|---|---|
| HubSpot deals | `hubspot` | Forecast category |
| Salesforce opportunities | `salesforce` | Forecast Category |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with your forecast process document. Copy the coverage target and the category list into
the CONFIG of any skill that asks for them.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Forecast Method: Redwood Logistics

**Prepared:** 2026-11-24
**Based on:** pasted notes

forecast_method:
  owner: "Dana"
  period: ""
  categories: ["Commit", "Best Case", "Pipeline"]
  coverage_target: "3x quota"

## Not in the material
- period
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
