# Field Mapping Check

> **Goal:** Audits a field mapping sheet for a migration or integration.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share a field mapping sheet for a CRM
migration or integration, and it checks the sheet before any data moves. Five checks, plain pass or
flag, one line per mapping row.

It reads the sheet, not the systems. It adds no mappings, makes no suggestions and gives no scores.

## What it does

Each row of your sheet pairs a source field with a target field.

| Check | What it flags |
|---|---|
| A. Source field with no target | A source field that has nowhere to go, so its data will not move |
| B. Required target with no source | A required target field listed with nothing feeding it |
| C. Target mapped from more than one source | Two or more sources feeding one target, so one will overwrite the other |
| D. Type does not convert | A source type that cannot load into the target type, using the rules in CONFIG |
| E. Source longer than target | A source length greater than the target length, so values will be cut off or rejected |

Blank, unreadable and zero are kept apart. A blank type or length is skipped quietly. A value that
cannot be read goes in a "Rows that need a look" table, and only the check that needs it is skipped.
Nothing is guessed.

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## Get your mapping sheet

You need a CSV with one row per mapping. The headers can be named anything, as long as CONFIG
matches them.

**Required columns:** a source field and a target field.

**Optional columns:** source type, target type, target required, source length, target length. Leave
the matching CONFIG entries blank to skip checks B, D and E.

**HubSpot:** go to Settings, then Data Management, then Properties, choose the object, and use
Export to get the property list. Copy the property names, types and any limits you want to check into
your mapping sheet.

**Salesforce:** go to Setup, then Object Manager, choose the object, open Fields & Relationships and
export the list. Field lengths are not in that export, so add the Source Length and Target Length
columns by hand.

**Marketo and Pardot:** not applicable. A mapping sheet is not a leads, score or send export, so
there is no preset for either.

## Which preset to use

| Your mapping sheet uses | Set `platform` to |
|---|---|
| HubSpot property names and types (`single-line text`, `dropdown select`) | `hubspot` |
| Salesforce API names and data types (`Text Area (Long)`, `Date/Time`) | `salesforce` |
| Your own headers and types | Leave blank and edit the values in CONFIG |

Both presets are starting points. The header names and type names are unverified guesses, so rename
them to match your sheet.

## Adjust the config

All settings sit in the CONFIG block at the top of `SKILL.md`.

- `columns`: the header text for each column. Blank the type, required or length entries to skip
  checks D, B or E.
- `types`: every type name that can appear in your sheet, each mapped to a group. A type that is not
  listed cannot be read.
- `conversions`: for each group, the groups it can load into. Same group always passes. Edit this to
  match how your target system behaves.

## Sample output

From `sample_data.csv` (32 rows). Trimmed here to the summary and a few flagged rows. The full report
is in `examples/sample_data_expected_output.md`.

```
# Field Mapping Check Report

**Summary**
- Rows in file: 32
- Rows checked: 31
- Rows flagged: 10
- Rows not checked: 1
- Rows that need a look: 2
- Checks skipped: None

## Flagged rows
| Row | Source | Target | Failed checks |
|---|---|---|---|
| 8 | Phone | phone | E: source length 40 is longer than target length 20 |
| 9 | Fax | (none) | A: source field has no target |
| 21 | Work Email | email | C: target also mapped in row 22 |
| 31 | (none) | account_id | B: required target has no source |
```

## Testing after edits

The `examples/` folder holds small CSVs, each with an `expected_output.md`. After any change to
`SKILL.md`, run every example and compare the report with the expected file. See
`examples/README.md` for the config each one needs.

## Want this running every month?

This starter is a one-time snapshot. Scaylr's AI agents for RevOps keep your CRM data clean on a
schedule, so problems get caught while they are still small.

See how it works: https://hyperscayle.com/what-we-do/scaylr-ai-agents-for-revops

## License

CC BY 4.0. Use it, change it, share it, and credit Hyperscayle. See `LICENSE`.
