# Lifecycle Stage Design

> **Goal:** Writes your lifecycle stages, definitions and entry and exit rules down in one place.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a process doc or a
CRM export, and it returns one filled `lifecycle_design` block: your lifecycle stages, what each one
means, how a record enters and leaves it, who owns it, and how you handle backward moves, recycling and
disqualified records. It writes your design down in one place.

Every value comes from what you shared. It does not look anything up, guess, improve your wording, or
recommend stages. A gap stays blank and is listed. Two places that disagree are shown side by side,
never settled for you. It is guidance for writing a design down, not an audit. It gives no scores.

To check records that already sit in the wrong stage, use `lifecycle-leak-finder`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| stage_field | The field that holds the stage, as named in notes or the export header |
| stages | A stage list given in an order. Each stage has a name, definition, entry, exit and owner |
| stages_seen_unordered | The distinct stage values in an export, A to Z, when no order is stated |
| backward_moves | What the material says about a record moving back a stage |
| recycle_path | Where a record goes when it is sent back for more nurturing |
| disqualified_handling | What happens to a record that is disqualified |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a process doc, or both. Or share a CSV export. For one company at a time.

**HubSpot:** export contacts with the lifecycle stage.

**Salesforce:** export leads with the status.

**Marketo:** export a smart list of leads with the lead status.

**Pardot:** export prospects with the status.

An export only shows which values are in use. It cannot show definitions, entry or exit rules, or
owners, so those stay blank unless your notes cover them.

## Which preset to use

| Your export looks like | Set `platform` to | Stage column |
|---|---|---|
| HubSpot contacts | `hubspot` | Lifecycle Stage |
| Salesforce leads | `salesforce` | Status |
| Marketo leads | `marketo` | Lead Status |
| Pardot prospects | `pardot` | Status |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with your other process docs. Copy the stage names into the CONFIG of any skill that
asks for them.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Lifecycle Design: Acme Cloud Services

**Prepared:** 2026-11-24
**Based on:** pasted notes

lifecycle_design:
  stage_field: "Lifecycle Stage"
  stages:
    - name: "MQL"
      definition: ""
      entry: "The lead reaches 50 points"
      exit: "Sales accepts or rejects it within 2 days"
      owned_by: "Marketing"
  recycle_path: ""

## Not in the material
- recycle_path
- stages.MQL.definition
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
