# Warehouse Data Architecture Notes for HubSpot and Salesforce

> **Goal:** Writes down how your team's warehouse-based data architecture works from your notes or a table export, so you can see what is stated, what is missing and what disagrees.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a document or a sync
export, and it returns one filled `warehouse_data_architecture` block: a summary, the warehouse, the sources,
how data is loaded, how it is modeled, what is synced back, who has access, the ownership, open items, the CRM
objects your material names and the CRM objects that appear in an export. It writes your warehouse-based data
architecture down in one place so you can see what is stated, what is missing and what disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or design anything for you. A gap stays blank and is listed. Two places that disagree are shown side
by side, never settled for you. It is guidance for writing your architecture down, not an audit. It connects
to no warehouse, runs no query, checks no sync and does not say whether the design is right. Sync names,
record IDs, field values, row counts, sync times, owner names and error text in an export are not copied.
Connection strings, host names, logins, passwords, keys and individual names are left out.

To write down your CRM setup, use `crm-implementation-notes`. To write down your shared go-to-market context,
use `shared-gtm-context`. To write down how your team uses AI and call insights, use
`ai-gtm-call-insights-notes`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| summary | The material's own short statement of how the architecture works, in its words |
| warehouse | Which warehouse the material says holds the data, in its words |
| sources | The systems the material says feed the warehouse, in its words |
| loading | How and how often the material says data gets in, in its words |
| modeling | How the material says data is shaped into tables or models, in its words |
| sync_back | What the material says moves back to the CRM or other tools, in its words |
| access | Who the material says may read or change the warehouse, by role or team |
| ownership | Who the material says owns the warehouse, the models and the syncs, by title or team |
| open_items | The unfinished work or gaps the material states, in its words |
| objects_named | The CRM objects the material names, A to Z |
| objects_seen | The distinct values in the object column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a document, or both. Or share a CSV export of your syncs or synced objects with an object
column. For one company at a time.

**HubSpot:** export your synced objects with the Object Type column.

**Salesforce:** export your synced objects with the Object column.

An export only shows the objects its rows hold. It cannot show your architecture, so every key except
`objects_seen` stays blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Object column |
|---|---|---|
| HubSpot synced objects | `hubspot` | Object Type |
| Salesforce synced objects | `salesforce` | Object |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your data documentation. Share it with RevOps, analytics, sales
leaders and marketing, and hand it to any new hire or consultant, so everyone works from the same written
architecture.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# Warehouse Data Architecture Notes: Fernhill Retail

**Prepared:** 2026-11-24
**Based on:** pasted notes

warehouse_data_architecture:
  warehouse: "Snowflake holds all go-to-market data"
  loading: "A managed connector loads the CRM every night"
  sync_back: "Account health scores are written back to the CRM"
  objects_named: ["Companies", "Contacts", "Deals"]

## Not in the material
- objects_seen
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
