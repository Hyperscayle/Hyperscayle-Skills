# Handoff SLAs

> **Goal:** Writes your handoffs between teams and their time limits down in one place.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a process doc or a
CRM export, and it returns one filled `handoff_sla_design` block: each handoff between teams with who
sends it, who receives it, what triggers it and the time limit, plus what counts as accepted, what
happens on a rejection and what happens when a time limit is missed. It writes your handoffs down in
one place.

Every value comes from what you shared. It does not look anything up, guess, improve your wording, or
recommend a time limit. A gap stays blank and is listed. Two places that disagree are shown side by
side, never settled for you. It is guidance for writing a design down, not an audit. It gives no scores.

To check how fast leads are routed and touched, use `routing-and-speed-check`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| status_field | The field that tracks the handoff, as named in notes or the export header |
| handoffs | Each handoff in the notes, with name, from, to, trigger and sla |
| statuses_seen | The distinct status values in an export, A to Z |
| acceptance | What the material says counts as the receiver taking the handoff |
| rejection | What the material says happens when the receiver sends it back |
| escalation | What the material says happens when a time limit is missed |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a process doc, or both. Or share a CSV export. For one company at a time.

**HubSpot:** export contacts with Lead Status.

**Salesforce:** export leads with Status.

**Marketo:** export a smart list of leads with Lead Status.

**Pardot:** export prospects with Status.

An export only shows which statuses records hold. It cannot show the handoffs or their time limits, so
`handoffs`, acceptance, rejection and escalation stay blank unless your notes cover them.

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

Keep the block with your other process docs. Copy the team names and time limits into the CONFIG of
any skill that asks for them.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Handoff SLAs: Northwind Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

handoff_sla_design:
  handoffs:
    - name: "Marketing to SDR"
      sla: "within 1 business day"
    - name: "AE to Client Success"
      sla: ""

## Not in the material
- statuses_seen
- handoffs.AE to Client Success.sla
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
