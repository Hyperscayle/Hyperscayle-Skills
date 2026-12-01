# Quota and Comp Sanity Check

> **Goal:** Writes your quota and comp rules down in one place: how quota is measured and set, the comp structure, who owns the plan and how it changes.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a plan document or
a quota export, and it returns one filled `quota_comp_plan` block: how quota is measured, how it is set,
the comp structure, who owns the plan, how it is changed and how often it is reviewed. It writes your
quota and comp rules down in one place so you can see what is stated, what is missing and what disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or recommend quotas or pay. A gap stays blank and is listed. Two places that disagree are shown
side by side, never settled for you. It is guidance for writing the plan down, not an audit. It gives no
scores, never works out attainment or payout, and does not judge whether a plan is fair. Quota amounts in
an export and pay figures for named people are not copied.

To write down territory and capacity rules, use `territory-capacity-planning`. To write down your metric
definitions, use `metrics-dictionary`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| quota_basis | What the material says quota is measured on, in its words |
| quota_setting_rules | How the material says quota is set |
| comp_structure | How the material says reps are paid, in its words |
| owner | The person or team the material names as owning the plan |
| change_process | How the material says a quota or the plan is changed |
| review_cadence | How often the material says the plan is reviewed |
| plans_seen | The distinct values in the plan column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a plan document, or both. Or share a CSV export of your quota plans with a plan column.
For one company at a time.

**HubSpot:** export goals with the Goal Name column.

**Salesforce:** export quotas with the Quota Plan column.

An export only shows plan names. It cannot show the rules, so every key except `plans_seen` stays blank
unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Plan column |
|---|---|---|
| HubSpot goals | `hubspot` | Goal Name |
| Salesforce quotas | `salesforce` | Quota Plan |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your comp plan. Share it with the people who set quotas, so they
know the rules and who to ask.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Quota and Comp Plan: Riverbend Supply

**Prepared:** 2026-11-24
**Based on:** pasted notes

quota_comp_plan:
  quota_basis: "Quota is measured on new bookings"
  owner: "Priya"
  review_cadence: "The plan is reviewed every January"

## Not in the material
- plans_seen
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
