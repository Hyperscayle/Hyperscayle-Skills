# Outbound and Inbound Ops Notes for HubSpot, Salesforce, Marketo and Pardot

> **Goal:** Writes down your outbound and inbound process from your notes or a lead export, so you can see what is stated, what is missing and what disagrees.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a document or a lead
export, and it returns one filled `outbound_inbound_ops` block: a summary, the outbound process, the inbound
process, the channels, the prospect lists, the sequences, how leads are responded to, the handoff to sales,
open items, the lead statuses your material names and the lead statuses that appear in an export. It writes
your outbound and inbound process down in one place so you can see what is stated, what is missing and what
disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or write a process for you. A gap stays blank and is listed. Two places that disagree are shown side
by side, never settled for you. It is guidance for writing your process down, not an audit. It builds no
list, writes no sequence, scores no lead and does not say whether a process works.
Lead names, contact names, email addresses, phone numbers, company names, owner names, sources and dates in
an export are not copied. Logins, passwords, keys, prospect lists, send limits, response-time figures and
individual names are left out.

To write down your pricing and quoting process, use `pricing-ops-notes`. To write down your CRM setup, use
`crm-implementation-notes`. To write down your shared go-to-market context, use `shared-gtm-context`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| summary | The material's own short statement of how outbound and inbound run, in its words |
| outbound_process | How the material says the team reaches out to prospects it picked, in its words |
| inbound_process | How the material says people who come to the company are captured and handled, in its words |
| channels | The channels the material says are used, in its words |
| prospect_lists | Where the material says outbound lists come from and how they are built, in its words |
| sequences | How the material says outreach sequences or cadences are set up and run, in its words, without figures |
| lead_response | How the material says a new inbound lead is responded to, in its words, without figures |
| handoff_to_sales | How the material says a lead passes to a sales rep, and what the rep does next, in its words |
| open_items | The unfinished work or gaps the material states, in its words |
| lead_statuses_named | The lead statuses the material names, A to Z |
| lead_statuses_seen | The distinct values in the status column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a document, or both. Or share a CSV export of your leads, contacts or prospects with a status
column. For one company at a time.

**HubSpot:** export contacts with the Lead Status column.

**Salesforce:** export leads with the Status column.

**Marketo:** export leads with the Lead Status column.

**Pardot:** export prospects with the Status column.

An export only shows the statuses your leads hold. It cannot show your process, so every key except
`lead_statuses_seen` stays blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Status column |
|---|---|---|
| HubSpot contacts | `hubspot` | Lead Status |
| Salesforce leads | `salesforce` | Status |
| Marketo leads | `marketo` | Lead Status |
| Pardot prospects | `pardot` | Status |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your go-to-market documentation. Share it with sales leaders,
marketing, sales development and RevOps, and hand it to any new hire or consultant, so everyone works from
the same written process.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Outbound and Inbound Ops Notes: Northgate Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

outbound_inbound_ops:
  channels: "Email, phone and LinkedIn outreach, plus webinars and events"
  lead_response: "A sales development rep follows up on every demo request"
  handoff_to_sales: "A qualified lead is assigned to an account executive in the CRM"
  lead_statuses_named: ["new", "qualified", "unqualified", "working"]

## Not in the material
- lead_statuses_seen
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
