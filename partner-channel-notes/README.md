# Partner and Channel Notes for HubSpot and Salesforce

> **Goal:** Writes down your partner and channel notes as you state them: summary, partner onboarding, deal registration, referral handoff, attribution credit, payout process, enablement, partner reviews, open items, plus the partner types that appear in an account export.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a document or an account
export, and it returns one filled `partner_channel` block: a summary, how new partners are onboarded, how
deals are registered, how referrals are handed to sales, how partner credit is attributed, how partners are
paid, how partners are enabled, how partners are reviewed, open items, the partner types your material names
and the partner types that appear in an export. It writes your partner and channel process down in one place
so you can see what is stated, what is missing and what disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or write steps for you. A gap stays blank and is listed. Two places that disagree are shown side
by side, never settled for you. It is guidance for writing your process down, not an audit. It designs no
program, scores no partner, forecasts no partner revenue and does not say whether a program is right.
Account names, amounts and partner names in an export are not copied. Logins, passwords, keys, prices,
commission rates, payout amounts, contract terms, personal details and individual names are left out.

To write down your CRM setup, use `crm-implementation-notes`. To write down your tech stack and data
governance, use `tech-stack-data-governance`. To write down your RevOps structure and change process, use
`change-management-revops-org`. To write down your shared go-to-market context, use `shared-gtm-context`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| summary | The material's own short statement of how partner and channel work runs, in its words |
| partner_onboarding | How the material says a new partner is signed up and started, in its words |
| deal_registration | How the material says a partner registers or claims a deal, in its words |
| referral_handoff | How the material says a referral is passed to sales, in its words |
| attribution_credit | How the material says a closed deal is credited to a partner, in its words |
| payout_process | How and when the material says partners are paid, in its words |
| enablement | How the material says partners are trained or given materials, in its words |
| partner_reviews | How often and how the material says partners are reviewed, in its words |
| open_items | The unfinished work or gaps the material states, in its words |
| partner_types_named | The partner types the material names, A to Z |
| partner_types_seen | The distinct values in the partner type column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a document, or both. Or share a CSV export of your accounts with a partner type column. For one
company at a time.

**HubSpot:** export companies with the Partner Type column.

**Salesforce:** export accounts with the Account Type column.

An export only shows the partner types your accounts hold. It cannot show your process, so every key
except `partner_types_seen` stays blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Partner type column |
|---|---|---|
| HubSpot companies | `hubspot` | Partner Type |
| Salesforce accounts | `salesforce` | Account Type |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your partner program documentation. Share it with sales, the
channel team, finance and RevOps, and hand it to any new hire or consultant, so everyone works from the same
written process.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Partner and Channel Notes: Northgate Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

partner_channel:
  deal_registration: "Partners register a deal in a shared form and the channel manager confirms it within two working days"
  attribution_credit: "A closed deal is credited to the partner that registered it first"
  partner_reviews: "Each partner has a review every six months"
  partner_types_named: ["referral partners", "resellers", "technology partners"]

## Not in the material
- partner_types_seen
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
