# Territory and Capacity Planning

> **Goal:** Writes your territory and capacity rules down in one place: territories, how accounts are assigned, limits per rep, who owns the plan and how it changes.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a planning document or
an account export, and it returns one filled `territory_plan` block: the territories your team defines,
how accounts are assigned to them, the capacity rules per rep, who owns the plan, how a territory is
changed and how often the plan is reviewed. It writes your territory and capacity rules down in one place.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or recommend territories, account limits or headcount. A gap stays blank and is listed. Two places
that disagree are shown side by side, never settled for you. It is guidance for writing the plan down, not
an audit. It gives no scores and does not check that a split is fair.

To write down your metric definitions, use `metrics-dictionary`. To write down shared go-to-market terms,
use `shared-gtm-context`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| territories | The territory names the material says the team defines, in its order |
| assignment_basis | How the material says accounts are assigned to a territory |
| capacity_rules | How the material says capacity per rep is set, in its words |
| owner | The person or team the material names as owning the plan |
| change_process | How the material says a territory is changed |
| review_cadence | How often the material says the plan is reviewed |
| territories_seen | The distinct values in the territory column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a planning document, or both. Or share a CSV export of your accounts with a territory
column. For one company at a time.

**HubSpot:** export companies with the Territory column.

**Salesforce:** export accounts with the Territory Name column.

An export only shows the names the system holds. It cannot show the rules, so `territories`,
`assignment_basis`, `capacity_rules`, `owner`, `change_process` and `review_cadence` stay blank unless
your notes cover them.

## Which preset to use

| Your export looks like | Set `platform` to | Territory column |
|---|---|---|
| HubSpot companies | `hubspot` | Territory |
| Salesforce accounts | `salesforce` | Territory Name |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your territory plan. Share it with the team that assigns accounts,
so they know the rules and who to ask.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Territory Plan: Northfield Freight

**Prepared:** 2026-11-24
**Based on:** pasted notes

territory_plan:
  territories: ["West", "Central", "East"]
  capacity_rules: "Each rep carries up to 60 named accounts"
  owner: "Dana"

## Not in the material
- territories_seen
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
