# Win-Loss and Revival

> **Goal:** Writes your win-loss approach down in one place: closed-lost reasons, review, client interviews, revival rule, owner and cadence.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a planning document or
a deal export, and it returns one filled `win_loss_plan` block: the closed-lost reasons you use, how lost
deals are reviewed, how clients are interviewed, the rule for reviving lost deals, who owns it and how
often it is reviewed. It writes your win-loss approach down in one place.

Every value comes from what you shared. It does not look anything up, guess, improve your wording, or
recommend which reasons to use or when to revive a deal. A gap stays blank and is listed. Two places that
disagree are shown side by side, never settled for you. It is guidance for writing an approach down, not
an audit. It gives no scores and predicts no outcome.

To check how long deals take to close, use `deal-velocity`. To check where deals drop out of the funnel,
use `funnel-conversion-audit`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| loss_reasons | The closed-lost reasons the material lists, in its order |
| review | How the material says lost deals are looked at |
| interview_approach | How the material says clients are asked why they chose or passed |
| revival_rule | The rule the material states for bringing a lost deal back |
| owner | The person or team the material names as owning win-loss |
| review_cadence | How often the material says the program is reviewed |
| loss_reasons_seen | The distinct values in the loss reason column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a planning document, or both. Or share a CSV export of lost deals. For one company at a time.

**HubSpot:** export deals with Closed lost reason.

**Salesforce:** export opportunities with Loss Reason.

An export only shows which reasons the lost deals hold. It cannot show the approach, so `review`,
`interview_approach`, `revival_rule`, `owner`, `review_cadence` and `loss_reasons` stay blank unless your
notes cover them.

## Which preset to use

| Your export looks like | Set `platform` to | Loss reason column |
|---|---|---|
| HubSpot deals | `hubspot` | Closed lost reason |
| Salesforce opportunities | `salesforce` | Loss Reason |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with your sales process document. Use the reason list when you set up the closed-lost
picklist, and share the revival rule with the team that works lost deals.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Win-Loss and Revival: Redwood Logistics

**Prepared:** 2026-11-24
**Based on:** pasted notes

win_loss_plan:
  loss_reasons: ["Price", "No Budget", "Competitor", "No Decision"]
  revival_rule: "A lost deal can be revived after 90 days"
  owner: "Marcus"

## Not in the material
- loss_reasons_seen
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
