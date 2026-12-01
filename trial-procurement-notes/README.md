# Trial and Procurement Notes for HubSpot and Salesforce

> **Goal:** Writes down your trial and procurement notes as you state them: summary, trial process, success criteria, security review, legal review, procurement steps, approvals, timeline, open items, plus the trial statuses that appear in a deal export.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a document or a deal
export, and it returns one filled `trial_procurement` block: a summary, how a trial runs, the success
criteria, the security review, the legal review, the procurement steps, the approvals, the timeline, open
items, the trial statuses your material names and the trial statuses that appear in an export. It writes your
trial and procurement process down in one place so you can see what is stated, what is missing and what
disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or write steps for you. A gap stays blank and is listed. Two places that disagree are shown side
by side, never settled for you. It is guidance for writing your process down, not an audit. It designs no
trial, scores no deal, forecasts no close and does not say whether a process is right.
Deal names, account names, owner names, amounts and dates in an export are not copied. Logins, passwords,
keys, prices, discounts, contract terms, security questionnaire answers and individual names are left out.

To write down your CRM setup, use `crm-implementation-notes`. To write down your tech stack and data
governance, use `tech-stack-data-governance`. To write down your shared go-to-market context, use
`shared-gtm-context`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| summary | The material's own short statement of how trials and procurement run, in its words |
| trial_process | How the material says a trial or proof of concept is set up and run, in its words |
| success_criteria | How the material says a trial is judged to have succeeded, in its words |
| security_review | How the material says a buyer's security review is handled, in its words |
| legal_review | How the material says a buyer's legal review is handled, in its words |
| procurement_steps | The steps the material says a deal takes through procurement, in its words |
| approvals | Who or what the material says must approve a deal, by title or team |
| timeline | How long the material says the trial, reviews or procurement take, in its words |
| open_items | The unfinished work or gaps the material states, in its words |
| trial_statuses_named | The trial or procurement statuses the material names, A to Z |
| trial_statuses_seen | The distinct values in the status column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a document, or both. Or share a CSV export of your deals or accounts with a trial status
column. For one company at a time.

**HubSpot:** export deals with the Trial Status column.

**Salesforce:** export opportunities with the Trial Status column.

An export only shows the statuses your deals hold. It cannot show your process, so every key except
`trial_statuses_seen` stays blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Status column |
|---|---|---|
| HubSpot deals | `hubspot` | Trial Status |
| Salesforce opportunities | `salesforce` | Trial Status |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your sales process documentation. Share it with sales leaders, sales
engineers, deal desk, security and legal contacts and RevOps, and hand it to any new hire or consultant, so
everyone works from the same written process.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Trial and Procurement Notes: Northgate Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

trial_procurement:
  trial_process: "A trial runs in a shared workspace with a named success plan"
  security_review: "The security team sends its standard review pack at the start of procurement"
  approvals: "A deal over the standard level needs the finance lead to approve"
  trial_statuses_named: ["in procurement", "in trial", "security review"]

## Not in the material
- trial_statuses_seen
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
