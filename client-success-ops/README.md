# Client Success Ops Notes for HubSpot and Salesforce

> **Goal:** Writes down your client success ops as you state them: summary, sales handoff, health tracking, renewals, expansion, escalation, review cadence, churn reasons, open items, plus the health values that appear in an account export.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a document or an account
export, and it returns one filled `client_success_ops` block: a summary, the handoff from sales, how health
is tracked, renewals, expansion, escalation, the review cadence, churn reasons, open items, the health
levels your material names and the health values that appear in an export. It writes your client success
process down in one place so you can see what is stated, what is missing and what disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or write steps for you. A gap stays blank and is listed. Two places that disagree are shown side
by side, never settled for you. It is guidance for writing your process down, not an audit. It scores no
account, predicts no churn, checks no process and does not say whether a process is right. Account names,
amounts and client names in an export are not copied. Logins, passwords, keys, prices, renewal amounts,
personal details and individual names are left out.

To write down your CRM setup, use `crm-implementation-notes`. To write down your tech stack and data
governance, use `tech-stack-data-governance`. To write down your RevOps structure and change process, use
`change-management-revops-org`. To write down your shared go-to-market context, use `shared-gtm-context`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| summary | The material's own short statement of how client success runs, in its words |
| onboarding_handoff | What the material says about handing a new client from sales to success, in its words |
| health_tracking | How the material says account health is tracked, in its words |
| renewal_process | What the material says about renewals, in its words |
| expansion_process | What the material says about expansion, in its words |
| escalation_path | Where the material says problems go, in its words |
| review_cadence | How often the material says clients are reviewed, in its words |
| churn_reasons | The reasons the material says clients leave, in its words |
| open_items | The unfinished work or gaps the material states, in its words |
| health_levels_named | The health levels the material names, A to Z |
| health_levels_seen | The distinct values in the health column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a document, or both. Or share a CSV export of your accounts with a health column. For one
company at a time.

**HubSpot:** export companies with the Account Health column.

**Salesforce:** export accounts with the Health Status column.

An export only shows the health values your accounts hold. It cannot show your process, so every key
except `health_levels_seen` stays blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Health column |
|---|---|---|
| HubSpot companies | `hubspot` | Account Health |
| Salesforce accounts | `salesforce` | Health Status |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your client success documentation. Share it with sales, success,
finance and RevOps, and hand it to any new hire or consultant, so everyone works from the same written
process.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Client Success Ops Notes: Larkfield Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

client_success_ops:
  onboarding_handoff: "Sales hands each new client to success with a call and a written brief"
  renewal_process: "Renewals start 90 days before the contract end and the success manager owns them"
  review_cadence: "Each client gets a review every quarter"
  health_levels_named: ["Amber", "Green", "Red"]

## Not in the material
- health_levels_seen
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
