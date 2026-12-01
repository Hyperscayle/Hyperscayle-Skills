# Pricing Ops Notes for HubSpot and Salesforce

> **Goal:** Writes down your pricing and quoting notes as you state them: summary, pricing model, packaging, quoting process, discount policy, approvals, price changes, renewal pricing, open items, plus the approval statuses named in your notes and those that appear in a quote or deal export.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a document or a quote or
deal export, and it returns one filled `pricing_ops` block: a summary, the pricing model, the packaging, the
quoting process, the discount policy, the approvals, how price changes are made, renewal pricing, open items,
the approval statuses your material names and the approval statuses that appear in an export. It writes your
pricing and quoting process down in one place so you can see what is stated, what is missing and what
disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or write policy for you. A gap stays blank and is listed. Two places that disagree are shown side
by side, never settled for you. It is guidance for writing your process down, not an audit. It sets no price,
designs no packaging, scores no deal and does not say whether a policy is right.
Quote names, deal names, account names, owner names, prices, discounts and amounts in an export are not
copied. Logins, passwords, keys, price lists, discount percentages, margins, thresholds, contract terms and
individual names are left out.

To write down your trial and procurement process, use `trial-procurement-notes`. To write down your CRM
setup, use `crm-implementation-notes`. To write down your shared go-to-market context, use `shared-gtm-context`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| summary | The material's own short statement of how pricing and quoting run, in its words |
| pricing_model | How the material says the company charges, in its words |
| packaging | How the material says the offer is split into plans, tiers or add-ons, in its words |
| quoting_process | How the material says a quote is built, sent and approved, in its words |
| discount_policy | How the material says discounts are given, in its words, without figures |
| approvals | Who or what the material says must approve a discount or quote, by title or team |
| price_changes | How the material says a price change is requested, approved and rolled out, in its words |
| renewal_pricing | How the material says renewal prices are set, in its words, without figures |
| open_items | The unfinished work or gaps the material states, in its words |
| approval_statuses_named | The quote or discount approval statuses the material names, A to Z |
| approval_statuses_seen | The distinct values in the status column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a document, or both. Or share a CSV export of your quotes or deals with an approval status
column. For one company at a time.

**HubSpot:** export deals with the Discount Approval Status column.

**Salesforce:** export quotes or opportunities with the Approval Status column.

An export only shows the statuses your quotes hold. It cannot show your process, so every key except
`approval_statuses_seen` stays blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Status column |
|---|---|---|
| HubSpot deals | `hubspot` | Discount Approval Status |
| Salesforce quotes or opportunities | `salesforce` | Approval Status |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your pricing documentation. Share it with sales leaders, deal desk,
finance and RevOps, and hand it to any new hire or consultant, so everyone works from the same written
process.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Pricing Ops Notes: Northgate Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

pricing_ops:
  pricing_model: "Clients pay per seat on an annual plan"
  quoting_process: "A rep builds the quote in the CRM and deal desk reviews it before it is sent"
  approvals: "A discount beyond the standard level needs the finance lead to approve"
  approval_statuses_named: ["approved", "pending approval", "rejected"]

## Not in the material
- approval_statuses_seen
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
