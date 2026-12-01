# HubSpot and Salesforce Implementation Notes

> **Goal:** Writes down your HubSpot and Salesforce implementation notes as you state them: platform in use, objects used, custom properties, integrations, automations, user access, data migration, open items, plus the deal stages that appear in a deal export.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a document or a deal
export, and it returns one filled `crm_implementation_notes` block: a summary, the platform in use, the
objects used, custom properties, integrations, automations, user access, data migration, open items, the
deal stages your material names and the stages that appear in an export. It writes your HubSpot or
Salesforce setup down in one place so you can see what is stated, what is missing and what disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or write settings, fields or steps for you. A gap stays blank and is listed. Two places that
disagree are shown side by side, never settled for you. It is guidance for writing your setup down, not an
audit. It configures no CRM, plans no implementation, checks no settings and does not say whether a setup
is right. Deal names, amounts and client names in an export are not copied. Logins, passwords, keys,
licence prices, personal details and individual names are left out.

To write down your tech stack and data governance, use `tech-stack-data-governance`. To write down your
RevOps structure and change process, use `change-management-revops-org`. To write down your shared
go-to-market context, use `shared-gtm-context`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| summary | The material's own short statement of the setup, in its words |
| platform_in_use | The CRM the material says the company runs on, in its words |
| objects_used | The CRM objects the material says are in use, in its words |
| custom_properties | The custom properties the material names, in its words |
| integrations | The tools the material says are connected, in its words |
| automations | The workflows or flows the material names, in its words |
| user_access | Who the material says has access to what, by role or team, in its words |
| data_migration | What the material says about moving data, in its words |
| open_items | The unfinished work or gaps the material states, in its words |
| stages_named | The deal stages the material names, A to Z |
| stages_seen | The distinct values in the stage column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a document, or both. Or share a CSV export of your deals with a stage column. For one
company at a time.

**HubSpot:** export deals with the Deal Stage column.

**Salesforce:** export opportunities with the Stage column.

An export only shows the stages your deals hold. It cannot show your setup, so every key except
`stages_seen` stays blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Stage column |
|---|---|---|
| HubSpot deals | `hubspot` | Deal Stage |
| Salesforce opportunities | `salesforce` | Stage |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your CRM documentation. Share it with sales, marketing, finance
and RevOps, and hand it to any new admin or consultant, so everyone works from the same written setup.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# HubSpot and Salesforce Implementation Notes: Larkfield Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

crm_implementation_notes:
  platform_in_use: "We run on HubSpot"
  objects_used: "We use deals, companies and contacts"
  integrations: "Gmail logs email and Zoom logs meetings"
  data_migration: "Data was moved in from spreadsheets in March"
  stages_named: ["Closed Lost", "Closed Won", "Negotiation", "Proposal Sent", "Qualified"]

## Not in the material
- stages_seen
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
