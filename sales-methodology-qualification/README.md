# Sales Methodology and Qualification Gates

> **Goal:** Writes down your sales methodology and qualification gates as you state them: methodology, qualification criteria, stage exit gates, handoff rules, disqualification rules and named stages, plus the stages that appear in a deal export.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a sales playbook or a
deal export, and it returns one filled `sales_methodology_qualification` block: the sales methodology, the
qualification criteria, the stage exit gates, the handoff rules, the disqualification rules, the stages your
material names and the stages that appear in an export. It writes your sales rules down in one place so you
can see what is stated, what is missing and what disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or write rules for you. A gap stays blank and is listed. Two places that disagree are shown side
by side, never settled for you. It is guidance for writing the rules down, not an audit. It checks no deal
against a gate, gives no scores and makes no predictions. Deal names, amounts and client names in an export
are not copied.

To write down your ideal client profile, use `icp-builder`. To write down your messaging, use
`positioning-messaging`. To write down your shared go-to-market context, use `shared-gtm-context`. To write
down your metric definitions, use `metrics-dictionary`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| methodology | The sales methodology the material says the team uses, in its words |
| qualification_criteria | What the material says a deal must show to count as qualified, in its words |
| stage_exit_gates | What the material says must be true to leave a stage, in its words |
| handoff_rules | What the material says about passing a deal between teams or owners, in its words |
| disqualification_rules | What the material says makes a deal drop out, in its words |
| stages_named | The stages the material names, A to Z |
| stages_seen | The distinct values in the stage column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a sales playbook, or both. Or share a CSV export of your deals with a stage column. For one
company at a time.

**HubSpot:** export deals with the Deal Stage column.

**Salesforce:** export opportunities with the Stage column.

An export only shows the stages your deals hold. It cannot show your rules, so every key except
`stages_seen` stays blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Stage column |
|---|---|---|
| HubSpot deals | `hubspot` | Deal Stage |
| Salesforce opportunities | `salesforce` | Stage |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your sales process. Share it with sales, marketing and RevOps, so
everyone works from the same written rules.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Sales Methodology and Qualification Gates: Larkfield Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

sales_methodology_qualification:
  methodology: "We sell with MEDDICC"
  stage_exit_gates: "A deal leaves Discovery only when the buyer has named a budget owner"
  stages_named: ["Discovery", "Proposal", "Negotiation"]

## Not in the material
- stages_seen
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
