# Positioning and Messaging

> **Goal:** Writes down your positioning as you state it: value proposition, target audience, differentiators, proof points, messaging pillars and named competitors, plus the competitors that appear in a deal export.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a messaging document or
a deal export, and it returns one filled `positioning_messaging` block: the value proposition, the target
audience, the differentiators, the proof points, the messaging pillars, the competitors your material names
and the competitors that appear in an export. It writes your positioning down in one place so you can see
what is stated, what is missing and what disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or write claims for you. A gap stays blank and is listed. Two places that disagree are shown side
by side, never settled for you. It is guidance for writing the messaging down, not an audit. It gives no
scores and makes no predictions. Deal names, amounts and client names in an export are not copied.

To write down your ideal client profile, use `icp-builder`. To write down your shared go-to-market context,
use `shared-gtm-context`. To write down your metric definitions, use `metrics-dictionary`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| value_proposition | The statement of what the company offers and why it matters, in its words |
| target_audience | Who the material says the messaging speaks to, in its words |
| differentiators | What the material says sets the company apart, in its words |
| proof_points | The evidence the material gives for its claims, in its words |
| messaging_pillars | The themes the material says the messaging is built around, in its words |
| competitors_named | The competitors the material names, A to Z |
| competitors_seen | The distinct values in the competitor column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a messaging document, or both. Or share a CSV export of your deals with a competitor
column. For one company at a time.

**HubSpot:** export deals with the Competitor column.

**Salesforce:** export opportunities with the Competitors column.

An export only shows the competitors your deals hold. It cannot show how you position yourself, so every
key except `competitors_seen` stays blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Competitor column |
|---|---|---|
| HubSpot deals | `hubspot` | Competitor |
| Salesforce opportunities | `salesforce` | Competitors |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your go-to-market plan. Share it with sales, marketing and
RevOps, so everyone works from the same written messaging.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Positioning and Messaging: Larkfield Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

positioning_messaging:
  value_proposition: "We help warehouse teams ship orders without the weekly spreadsheet scramble"
  messaging_pillars: "Our messaging is built around speed, accuracy and visibility"
  competitors_named: ["Brightline", "Corvane"]

## Not in the material
- competitors_seen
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
