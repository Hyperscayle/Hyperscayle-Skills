# Revenue Finance Notes for HubSpot and Salesforce

> **Goal:** Writes down how your team reads revenue and responds when it slips from your notes or a report export, so you can see what is stated, what is missing and what disagrees.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a document or a report
export, and it returns one filled `revenue_finance` block: a summary, how revenue is read, the sources of
truth, the review cadence, what triggers a revenue crisis, how the team responds, how updates are shared, the
ownership, open items, the metrics your material names and the reports that appear in an export. It writes
how your team reads revenue and responds when it slips down in one place so you can see what is stated, what
is missing and what disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, score, improve your
wording, or design anything for you. A gap stays blank and is listed. Two places that disagree are shown side
by side, never settled for you. It is guidance for writing your revenue finance reading down, not an audit. It
connects to no finance system, pulls no figure, checks no number and does not say whether the process is
right. Dates, row counts, run times, owner names, deal names and amounts in an export are not copied. Bank
and account numbers, logins, passwords, keys, email addresses, phone numbers, individual names and client
names are left out.

To write down your CRM setup, use `crm-implementation-notes`. To write down your shared go-to-market context,
use `shared-gtm-context`. To write down your warehouse-based data architecture, use
`warehouse-data-architecture-notes`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| summary | The material's own short statement of how revenue is read and handled, in its words |
| metrics_read | How the material says revenue is defined and read, in its words |
| sources_of_truth | Which system or document the material says holds the trusted revenue figures, in its words |
| review_cadence | When and how often the material says revenue and the forecast are reviewed, in its words |
| crisis_triggers | What the material says counts as a revenue crisis and who declares it, in its words |
| crisis_response | What the material says the team does once a crisis is declared, in its words |
| communication | Who the material says is told, how and how often, in its words |
| ownership | Who the material says owns the definitions, the reports and the response, by title or team |
| open_items | The unfinished work or gaps the material states, in its words |
| metrics_named | The metrics and reports the material names, A to Z |
| metrics_seen | The distinct values in the report column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a document, or both. Or share a CSV export of your saved reports with a report name column.
For one company at a time.

**HubSpot:** export your reports list with the Report Name column.

**Salesforce:** export your reports list with the Report column.

An export only shows the reports its rows hold. It cannot show your process, so every key except
`metrics_seen` stays blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Report column |
|---|---|---|
| HubSpot reports list | `hubspot` | Report Name |
| Salesforce reports list | `salesforce` | Report |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your finance documentation. Share it with finance, RevOps, sales
leaders and the executive team, and hand it to any new hire or consultant, so everyone works from the same
written reading of revenue.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Revenue Finance Notes: Brightwell Logistics

**Prepared:** 2026-11-24
**Based on:** pasted notes

revenue_finance:
  sources_of_truth: "Finance keeps the booked and recognized figures in the billing system, and the CRM holds the pipeline"
  review_cadence: "Revenue and the forecast are reviewed every Monday in the revenue meeting"
  crisis_triggers: "A revenue crisis is declared when the quarter forecast drops 10 percent against plan, and the CRO declares it"
  metrics_named: ["Bookings Report", "Forecast Roll-up", "Pipeline Coverage"]

## Not in the material
- summary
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
