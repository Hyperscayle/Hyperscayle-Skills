# Annual and Revenue Planning

> **Goal:** Writes down your annual and revenue planning as you state it: planning period, revenue target, planning assumptions, planning process, plan owners and named deal types, plus the deal types that appear in a deal export.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a planning document or a
deal export, and it returns one filled `annual_revenue_planning` block: the planning period, the revenue
target, the planning assumptions, the planning process, who owns the plan, the deal types your material names
and the deal types that appear in an export. It writes your annual and revenue planning down in one place so
you can see what is stated, what is missing and what disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or write assumptions or steps for you. A gap stays blank and is listed. Two places that disagree are
shown side by side, never settled for you. It is guidance for writing your plan down, not an audit. It sets
no target, builds no plan, makes no forecast and does not say whether a plan is realistic. Deal names,
amounts and client names in an export are not copied. Individual rep quotas, compensation and contract terms
are left out.

To write down your sales methodology and qualification gates, use `sales-methodology-qualification`. To write
down your metric definitions, use `metrics-dictionary`. To write down your shared go-to-market context, use
`shared-gtm-context`. To write down your ideal client profile, use `icp-builder`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| planning_period | The period the material says the plan covers, in its words |
| revenue_target | The company-level revenue target the material states, in its words |
| planning_assumptions | What the material says the plan assumes, in its words |
| planning_process | What the material says about how and when the plan is made and reviewed, in its words |
| plan_owners | Who the material says owns the plan, in its words |
| deal_types_named | The deal types the material names, A to Z |
| deal_types_seen | The distinct values in the deal type column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a planning document, or both. Or share a CSV export of your deals with a deal type column. For
one company at a time.

**HubSpot:** export deals with the Deal Type column.

**Salesforce:** export opportunities with the Type column.

An export only shows the deal types your deals hold. It cannot show your plan, so every key except
`deal_types_seen` stays blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Deal type column |
|---|---|---|
| HubSpot deals | `hubspot` | Deal Type |
| Salesforce opportunities | `salesforce` | Type |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your annual plan. Share it with sales, marketing, finance and RevOps,
so everyone works from the same written plan basis.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Annual and Revenue Planning: Larkfield Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

annual_revenue_planning:
  planning_period: "Larkfield Software plans on a calendar year"
  revenue_target: "Our revenue target for 2027 is 12 million dollars"
  plan_owners: "The CRO owns the plan"
  deal_types_named: ["New Business", "Renewal"]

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
