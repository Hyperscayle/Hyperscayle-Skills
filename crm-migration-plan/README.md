# CRM Migration Plan

> **Goal:** Writes your CRM migration down in one place: systems, objects, cutover date, checks and rollback.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a project plan or a
CRM export, and it returns one filled `crm_migration_plan` block: the source and target systems, each
object being moved with how it maps and who owns it, the cutover date, how the move will be checked and
what happens if it has to be undone. It writes your migration down in one place.

Every value comes from what you shared. It does not look anything up, guess, improve your wording, or
recommend what to move or when. A gap stays blank and is listed. Two places that disagree are shown side
by side, never settled for you. It is guidance for writing a plan down, not an audit. It gives no scores.

To check a file before you import it, use `import-file-checker`. To check how fields line up between two
systems, use `field-mapping-check`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| systems | The source and target systems, as named in notes or a plan |
| objects | Each object being moved, with name, mapping and owner |
| record_types_seen | The distinct values in the record type column of an export, A to Z |
| cutover_date | The date the material gives for the switch |
| validation | How the material says the move will be checked |
| rollback | What the material says happens if the move has to be undone |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a project plan, or both. Or share a CSV export. For one company at a time.

**HubSpot:** export contacts with Contact type.

**Salesforce:** export accounts with Record Type.

**Marketo:** export a smart list of people with Person Type.

**Pardot:** export prospects with Prospect Type.

An export only shows which record types the data holds. It cannot show the plan, so `systems`,
`objects`, `cutover_date`, `validation` and `rollback` stay blank unless your notes cover them.

## Which preset to use

| Your export looks like | Set `platform` to | Record type column |
|---|---|---|
| HubSpot contacts | `hubspot` | Contact type |
| Salesforce accounts | `salesforce` | Record Type |
| Marketo people | `marketo` | Person Type |
| Pardot prospects | `pardot` | Prospect Type |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with your project plan. Copy the object list and the cutover date into the CONFIG of any
skill that asks for them.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# CRM Migration Plan: Northwind Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

crm_migration_plan:
  systems:
    source: "HubSpot"
    target: "Salesforce"
  cutover_date: "2027-01-18"
  rollback: ""

## Not in the material
- record_types_seen
- rollback
- objects.Deals.owner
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
