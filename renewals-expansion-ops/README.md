# Renewals and Expansion Ops

> **Goal:** Writes your renewal and expansion rules down in one place: who owns renewals, when renewal work starts, what counts as expansion, how deals are handed off and the renewal terms.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a renewals document or
a deal export, and it returns one filled `renewal_expansion_plan` block: who owns renewals, when renewal
work starts, what counts as expansion, how a deal is handed off, the renewal terms and how often the
process is reviewed. It writes your renewal and expansion rules down in one place so you can see what is
stated, what is missing and what disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or recommend a process. A gap stays blank and is listed. Two places that disagree are shown side
by side, never settled for you. It is guidance for writing the process down, not an audit. It gives no
scores, makes no predictions and does no math on renewal rates. Deal amounts in an export are not copied.

To write down your quota and comp rules, use `quota-comp-sanity-check`. To write down your metric
definitions, use `metrics-dictionary`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| renewal_owner | The person or team the material names as owning renewals |
| renewal_start_rule | When the material says renewal work starts |
| expansion_definition | What the material says counts as expansion |
| handoff_process | How the material says a deal is handed off |
| renewal_terms | The renewal terms the material states, in its words |
| review_cadence | How often the material says the process is reviewed |
| deal_types_seen | The distinct values in the deal type column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a renewals document, or both. Or share a CSV export of your deals with a deal type column.
For one company at a time.

**HubSpot:** export deals with the Deal Type column.

**Salesforce:** export opportunities with the Type column.

An export only shows deal types. It cannot show the rules, so every key except `deal_types_seen` stays
blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Deal type column |
|---|---|---|
| HubSpot deals | `hubspot` | Deal Type |
| Salesforce opportunities | `salesforce` | Type |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your renewals process. Share it with the people who run renewals
and expansion, so they know the rules and who to ask.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Renewal and Expansion Plan: Riverbend Supply

**Prepared:** 2026-11-24
**Based on:** pasted notes

renewal_expansion_plan:
  renewal_owner: "Account Management"
  renewal_start_rule: "Renewal work starts 90 days before the term ends"
  review_cadence: "The process is reviewed every July"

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
