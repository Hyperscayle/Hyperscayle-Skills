# Change Management and RevOps Org Design

> **Goal:** Writes down your change management and RevOps org design as you state them: summary, RevOps structure, roles and responsibilities, reporting lines, team sizes, change process, change communication, dependencies, plus the teams that appear in a deal export.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a document or a deal
export, and it returns one filled `change_management_revops_org` block: a summary, the RevOps structure,
roles and responsibilities, reporting lines, team sizes, the change process, how changes are communicated,
dependencies, the teams your material names and the teams that appear in an export. It writes your change
management and RevOps org design down in one place so you can see what is stated, what is missing and what
disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or write roles, rules or a structure for you. A gap stays blank and is listed. Two places that
disagree are shown side by side, never settled for you. It is guidance for writing your setup down, not an
audit. It designs no org, sets no process, checks no CRM and does not say whether a structure is right.
Deal names, amounts and client names in an export are not copied. Quotas, compensation, contract terms,
prices, personal details and individual names are left out.

To write down your tech stack and data governance, use `tech-stack-data-governance`. To write down your
operating cadence, use `operating-cadence-board-reporting`. To write down your shared go-to-market context,
use `shared-gtm-context`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| summary | The material's own short statement of the structure, in its words |
| revops_structure | How the material says RevOps is set up, in its words |
| roles_and_responsibilities | Who the material says is responsible for what, in its words |
| reporting_lines | Who the material says reports to whom, in its words |
| team_sizes | The team sizes the material states, in its words |
| change_process | How the material says changes are requested and approved, in its words |
| change_communication | How the material says changes are announced, in its words |
| dependencies | What the material says the structure or a change relies on, in its words |
| teams_named | The teams the material names, A to Z |
| teams_seen | The distinct values in the team column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a document, or both. Or share a CSV export of your deals with a team column. For one
company at a time.

**HubSpot:** export deals with the Team column.

**Salesforce:** export opportunities with the Owner Role column.

An export only shows the teams your deals hold. It cannot show your structure or process, so every key
except `teams_seen` stays blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Team column |
|---|---|---|
| HubSpot deals | `hubspot` | Team |
| Salesforce opportunities | `salesforce` | Owner Role |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your org design. Share it with sales, marketing, finance and
RevOps, so everyone works from the same written structure.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Change Management and RevOps Org Design: Larkfield Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

change_management_revops_org:
  revops_structure: "RevOps is a central team"
  reporting_lines: "The RevOps lead reports to the COO"
  team_sizes: "The RevOps team has 3 people today and 5 planned"
  change_process: "Changes to the CRM are requested in a ticket and approved by the RevOps lead"
  teams_named: ["client success", "marketing", "sales"]

## Not in the material
- teams_seen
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
