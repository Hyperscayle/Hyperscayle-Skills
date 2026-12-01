# Lead Routing Design

> **Goal:** Writes your lead routing rules, default owner and reassignment rules down in one place.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a process doc or a
CRM export, and it returns one filled `routing_design` block: your routing rules in the order they
apply, who gets each lead and how, the default owner, what happens when a lead is not worked, and what
happens to a lead with no owner. It writes your routing down in one place.

Every value comes from what you shared. It does not look anything up, guess, improve your wording, or
recommend how to route. A gap stays blank and is listed. Two places that disagree are shown side by
side, never settled for you. It is guidance for writing a design down, not an audit. It gives no scores.

To check how fast leads are routed and touched, use `routing-and-speed-check`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| owner_field | The field that holds the owner, as named in notes or the export header |
| rules | A rule list given in an order. Each rule has a name, condition, assign_to and method |
| owners_seen | The distinct owner values in an export, A to Z |
| default_owner | What the material says happens to a lead that matches no rule |
| reassignment | What the material says happens when a lead is not worked or the owner changes |
| unassigned_handling | What the material says happens to a lead with no owner |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a process doc, or both. Or share a CSV export. For one company at a time.

**HubSpot:** export contacts with the contact owner.

**Salesforce:** export leads with the lead owner.

**Marketo:** export a smart list of leads with the lead owner.

**Pardot:** export prospects with the assigned to column.

An export only shows who owns records. It cannot show why, so rules, the default owner and the
reassignment rule stay blank unless your notes cover them.

## Which preset to use

| Your export looks like | Set `platform` to | Owner column |
|---|---|---|
| HubSpot contacts | `hubspot` | Contact Owner |
| Salesforce leads | `salesforce` | Lead Owner |
| Marketo leads | `marketo` | Lead Owner |
| Pardot prospects | `pardot` | Assigned To |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with your other process docs. Copy the team and owner names into the CONFIG of any
skill that asks for them.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Routing Design: Northwind Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

routing_design:
  owner_field: "Lead Owner"
  rules:
    - name: "Named accounts"
      condition: "the lead's company is on the named account list"
      assign_to: "the account's assigned rep"
      method: ""
  default_owner: "Leads that match no rule go to Dana Cole"

## Not in the material
- owners_seen
- rules.Named accounts.method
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
