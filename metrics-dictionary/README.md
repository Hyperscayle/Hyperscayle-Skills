# Metrics Dictionary

> **Goal:** Writes your metric definitions down in one place: where they live, how each is calculated, who owns them and how they change.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a planning document or
a field list export, and it returns one filled `metrics_dictionary` block: the metrics your team defines,
where the definitions live, how each is calculated, who owns the dictionary, how a definition is changed
and how often it is reviewed. It writes your metric definitions down in one place.

Every value comes from what you shared. It does not look anything up, guess, improve your wording, or
recommend which metrics to track or how to calculate them. A gap stays blank and is listed. Two places
that disagree are shown side by side, never settled for you. It is guidance for writing definitions down,
not an audit. It gives no scores and does not check that a number is right.

To find which reports are missing, use `reporting-gap-finder`. To write down shared go-to-market terms,
use `shared-gtm-context`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| metrics | The metric names the material says the dictionary defines, in its order |
| definitions_location | Where the material says the definitions are kept |
| calculation_rules | How the material says a metric is calculated, in its words |
| owner | The person or team the material names as owning the dictionary |
| change_process | How the material says a definition is changed |
| review_cadence | How often the material says the dictionary is reviewed |
| metrics_seen | The distinct values in the name column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a planning document, or both. Or share a CSV export of your fields or properties. For one
company at a time.

**HubSpot:** export properties with the Property label column.

**Salesforce:** export fields with the Field Label column.

An export only shows the names the system holds. It cannot show the definitions, so `metrics`,
`definitions_location`, `calculation_rules`, `owner`, `change_process` and `review_cadence` stay blank
unless your notes cover them.

## Which preset to use

| Your export looks like | Set `platform` to | Name column |
|---|---|---|
| HubSpot properties | `hubspot` | Property label |
| Salesforce fields | `salesforce` | Field Label |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your metric definitions. Share it with the team that builds
reports, so they know where the definitions are and who to ask.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Metrics Dictionary: Redwood Logistics

**Prepared:** 2026-11-24
**Based on:** pasted notes

metrics_dictionary:
  metrics: ["Pipeline Created", "Win Rate", "Sales Cycle Length", "Net Revenue Retention"]
  owner: "Marcus"
  review_cadence: "The dictionary is reviewed every quarter"

## Not in the material
- metrics_seen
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
