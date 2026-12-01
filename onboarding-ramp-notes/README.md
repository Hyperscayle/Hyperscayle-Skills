# Onboarding and Sales Ramp Notes for HubSpot and Salesforce

> **Goal:** Writes down your onboarding and sales ramp notes as you state them: summary, new hire onboarding, first week, ramp plan, quota ramp, training, tools and access, milestones, open items, plus the roles that appear in a user export.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a document or a user
export, and it returns one filled `onboarding_ramp` block: a summary, how new hires are onboarded, what
happens in the first week, the ramp plan, how quota is phased in, the training, the tools and access, the
milestones, open items, the roles your material names and the roles that appear in an export. It writes your
onboarding and sales ramp down in one place so you can see what is stated, what is missing and what disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or write steps for you. A gap stays blank and is listed. Two places that disagree are shown side
by side, never settled for you. It is guidance for writing your process down, not an audit. It designs no
onboarding program, scores no ramp speed, forecasts no productivity and does not say whether a plan is right.
User names, email addresses and start dates in an export are not copied. Logins, passwords, keys, quota
amounts, percentages, compensation, personal details and individual names are left out.

To write down your CRM setup, use `crm-implementation-notes`. To write down your tech stack and data
governance, use `tech-stack-data-governance`. To write down your RevOps structure and change process, use
`change-management-revops-org`. To write down your shared go-to-market context, use `shared-gtm-context`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| summary | The material's own short statement of how onboarding and ramp runs, in its words |
| new_hire_onboarding | How the material says a new hire is brought on and started, in its words |
| first_week | What the material says happens in the first week, in its words |
| ramp_plan | How the material says a new hire ramps to full productivity, in its words |
| quota_ramp | How the material says quota is phased in, in its words, with no amounts |
| training | How the material says a new hire is trained, in its words |
| tools_and_access | The tools and access the material says a new hire gets, in its words |
| milestones | The checkpoints the material says a new hire reaches, in its words |
| open_items | The unfinished work or gaps the material states, in its words |
| roles_named | The roles the material names, A to Z |
| roles_seen | The distinct values in the role column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a document, or both. Or share a CSV export of your users with a role column. For one company at
a time.

**HubSpot:** export users with the Role column.

**Salesforce:** export users with the Role column.

An export only shows the roles your users hold. It cannot show your process, so every key except
`roles_seen` stays blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Role column |
|---|---|---|
| HubSpot users | `hubspot` | Role |
| Salesforce users | `salesforce` | Role |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your onboarding documentation. Share it with sales leaders, enablement,
people ops and RevOps, and hand it to any new hire or consultant, so everyone works from the same written
process.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Onboarding and Sales Ramp Notes: Northgate Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

onboarding_ramp:
  first_week: "A new rep spends the first week on product training and shadowing calls"
  quota_ramp: "Quota is phased in over the first three months"
  milestones: "A first call is booked by the end of week two"
  roles_named: ["account executive", "sales development rep"]

## Not in the material
- roles_seen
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
