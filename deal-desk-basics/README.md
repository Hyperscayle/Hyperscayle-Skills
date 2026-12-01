# Deal Desk Basics

> **Goal:** Writes your deal desk rules down in one place: who runs the deal desk, what sends a deal to it, who approves what, the discount rule, the rule for non-standard terms and the expected turnaround.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a deal desk document or
a deal export, and it returns one filled `deal_desk_basics` block: who runs the deal desk, what sends a deal
to it, who approves at each level, the discount rule, the rule for non-standard terms, the expected
turnaround and the approval statuses a deal can hold. It writes your deal desk rules down in one place so
you can see what is stated, what is missing and what disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or recommend a process. A gap stays blank and is listed. Two places that disagree are shown side
by side, never settled for you. It is guidance for writing the process down, not an audit. It gives no
scores, makes no predictions and does no math on discounts or margins. Deal amounts and discounts in an
export are not copied.

To write down your quota and comp rules, use `quota-comp-sanity-check`. To write down your renewal rules,
use `renewals-expansion-ops`. To write down your metric definitions, use `metrics-dictionary`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| deal_desk_owner | The person or team the material names as running the deal desk |
| request_triggers | What the material says sends a deal to the deal desk |
| approval_levels | Who the material says approves what, in its words |
| discount_rule | What the material says about discounts, in its words |
| nonstandard_terms_rule | What the material says about terms outside the standard, in its words |
| turnaround_expectation | How quickly the material says the deal desk responds |
| approval_statuses_seen | The distinct values in the approval status column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a deal desk document, or both. Or share a CSV export of your deals with an approval status
column. For one company at a time.

**HubSpot:** export deals with the Deal Approval Status column.

**Salesforce:** export opportunities with the Approval Status column.

An export only shows approval statuses. It cannot show the rules, so every key except
`approval_statuses_seen` stays blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Approval status column |
|---|---|---|
| HubSpot deals | `hubspot` | Deal Approval Status |
| Salesforce opportunities | `salesforce` | Approval Status |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your deal desk process. Share it with the reps and managers who
send deals to the desk, so they know the rules and who to ask.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Deal Desk Basics: Larkfield Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

deal_desk_basics:
  deal_desk_owner: "Revenue Operations"
  discount_rule: "Reps can give up to 5% off without approval"
  turnaround_expectation: "The deal desk replies within one business day"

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
