# Tech Stack and Data Governance

> **Goal:** Writes down your tech stack and data governance as you state them: systems in use, system owners, data standards, data owners, change approval, plus the deal types that appear in a deal export.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a document or a deal
export, and it returns one filled `tech_stack_data_governance` block: the systems in use, who owns the
systems, the data standards, who owns the data, how changes are approved, the deal types your material names
and the deal types that appear in an export. It writes your tech stack and data governance down in one place
so you can see what is stated, what is missing and what disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or write systems or rules for you. A gap stays blank and is listed. Two places that disagree are
shown side by side, never settled for you. It is guidance for writing your setup down, not an audit. It
chooses no tools, sets no standards, checks no CRM and does not say whether a setup is right. Deal names,
amounts and client names in an export are not copied. Individual rep quotas, compensation, contract terms,
logins and keys are left out.

To write down your operating cadence, use `operating-cadence-board-reporting`. To write down your metric
definitions, use `metrics-dictionary`. To write down your shared go-to-market context, use
`shared-gtm-context`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| systems_in_use | The systems the material says the company uses, in its words |
| system_owners | Who the material says owns or administers the systems, in its words |
| data_standards | The rules the material states for how data is entered or kept, in its words |
| data_owners | Who the material says is responsible for data quality, in its words |
| change_approval | How the material says changes to systems or fields are approved, in its words |
| deal_types_named | The deal types the material names, A to Z |
| deal_types_seen | The distinct values in the deal type column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a document, or both. Or share a CSV export of your deals with a deal type column. For one
company at a time.

**HubSpot:** export deals with the Deal Type column.

**Salesforce:** export opportunities with the Type column.

An export only shows the deal types your deals hold. It cannot show your systems or rules, so every key
except `deal_types_seen` stays blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Deal type column |
|---|---|---|
| HubSpot deals | `hubspot` | Deal Type |
| Salesforce opportunities | `salesforce` | Type |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your systems and data rules. Share it with sales, marketing, finance
and RevOps, so everyone works from the same written setup.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Tech Stack and Data Governance: Larkfield Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

tech_stack_data_governance:
  systems_in_use: "Larkfield Software uses HubSpot for its CRM and Slack for team chat"
  system_owners: "The RevOps lead owns the CRM"
  change_approval: "Changes to CRM fields are approved by the RevOps lead"
  deal_types_named: ["New Business", "Renewal", "Upsell"]

## Not in the material
- deal_types_seen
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
