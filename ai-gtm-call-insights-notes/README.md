# AI in GTM and Call Insights Notes for HubSpot and Salesforce

> **Goal:** Writes down how your team uses AI in go-to-market and call insights from your notes or a call export, so you can see what is stated, what is missing and what disagrees.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a document or a call
export, and it returns one filled `ai_gtm_call_insights` block: a summary, the AI use cases, how calls are
recorded, the call insights taken, the data used, the human review, the guardrails, the ownership, open
items, the call outcomes your material names and the call outcomes that appear in an export. It writes how
your team uses AI in go-to-market and call insights down in one place so you can see what is stated, what is
missing and what disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or write a policy for you. A gap stays blank and is listed. Two places that disagree are shown side
by side, never settled for you. It is guidance for writing your AI and call practice down, not an audit. It
listens to no call, summarizes no call, scores no call and does not say whether AI use is safe or works.
Call titles, contact names, email addresses, phone numbers, company names, owner names, dates, durations,
recordings and transcripts in an export are not copied. Transcripts, call quotes, recording links, logins,
passwords, keys and individual names are left out.

To write down your outbound and inbound process, use `outbound-inbound-ops-notes`. To write down your CRM
setup, use `crm-implementation-notes`. To write down your shared go-to-market context, use
`shared-gtm-context`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| summary | The material's own short statement of how the team uses AI in go-to-market and call insights, in its words |
| ai_use_cases | Where the material says AI is used, in its words |
| call_recording | How the material says calls are recorded, and which calls, in its words |
| call_insights | What the material says is taken from calls, in its words |
| data_used | The data the material says AI and call tools work from, in its words |
| human_review | How the material says people check AI output, in its words |
| guardrails | The rules the material states about how AI may and may not be used, in its words |
| ownership | Who the material says owns the AI tools, the call tool and the process, by title or team |
| open_items | The unfinished work or gaps the material states, in its words |
| call_outcomes_named | The call outcomes the material names, A to Z |
| call_outcomes_seen | The distinct values in the outcome column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a document, or both. Or share a CSV export of your calls with an outcome column. For one
company at a time.

**HubSpot:** export calls with the Call Outcome column.

**Salesforce:** export call activities with the Call Result column.

An export only shows the outcomes your calls hold. It cannot show your practice, so every key except
`call_outcomes_seen` stays blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Outcome column |
|---|---|---|
| HubSpot calls | `hubspot` | Call Outcome |
| Salesforce call activities | `salesforce` | Call Result |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your go-to-market documentation. Share it with sales leaders,
marketing, sales development and RevOps, and hand it to any new hire or consultant, so everyone works from
the same written practice.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# AI in GTM and Call Insights Notes: Larkspur Analytics

**Prepared:** 2026-11-24
**Based on:** pasted notes

ai_gtm_call_insights:
  call_recording: "All discovery and demo calls are recorded in the call tool"
  human_review: "A sales manager reads each summary before it is shared"
  guardrails: "AI output is never sent to a client without review"
  call_outcomes_named: ["Connected", "Left voicemail", "No answer"]

## Not in the material
- call_outcomes_seen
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
