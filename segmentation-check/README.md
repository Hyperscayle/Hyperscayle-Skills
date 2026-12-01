# Segmentation Check

> **Goal:** Checks that record size fits your size bands and is owned by the right people.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share an export of your companies,
accounts or leads, state your size bands and who covers each one, and it shows which records have no
size, which sizes fall outside every band, which records have no owner, which owners are not listed for
the record's band, and which bands have no owners or no records. Five checks, plain pass or flag.

It reads the export, not the live system. It does not reassign anything and it does not change your
CRM. It only reports what does not fit. It gives no scores. For saved segments and lists, use
`segment-rule-check`.

## What it does

| Check | What it flags |
|---|---|
| A. No size | A record with a blank size |
| B. Size outside every band | A readable size that no band includes (gaps between bands are allowed) |
| C. No owner | A record with a blank owner. Skipped if no owner column is set |
| D. Owner not listed for the band | An owner who is not on the list for the band the size falls in. Skipped if no owner column is set |
| E. Band set-up | A band with no owners listed, or a band that no checked record lands in. Flags the band, not a record |

A row with a blank record value goes in "Rows not checked". A size that cannot be read (`50-100`,
`about 50`, `1,200`, `-3`) goes in "Rows that need a look" and skips checks B and D for that row.
Nothing is guessed.

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## Get your export

You need a CSV with one row per record, for one kind of record at a time (companies, accounts or
leads). The headers can be named anything, as long as CONFIG matches them. Sizes must be whole numbers.

**Required columns:** a record ID (or name or email) and a size, such as number of employees.

**Optional column:** owner. Leave it blank in CONFIG to skip checks C and D.

**HubSpot:** open the company list, choose Export, and include the number of employees and the company
owner.

**Salesforce:** build an account report with the account ID, employees and account owner, and export it
as CSV.

**Marketo:** export a smart list of leads with the number of employees and the lead owner.

**Pardot:** export a prospect list with employees and the assigned user.

## Which preset to use

| Your export looks like | Set `platform` to |
|---|---|
| HubSpot companies | `hubspot_companies` |
| Salesforce accounts | `salesforce_accounts` |
| Marketo leads | `marketo_leads` |
| Pardot prospects | `pardot_prospects` |
| Your own headers | Leave blank and edit the values in CONFIG |

The presets are starting points. The header names are unverified guesses, so rename them to match
your file. Bands are never part of a preset.

## Adjust the config

All settings sit in the CONFIG block at the top of `SKILL.md`.

- `columns`: the header text for the record, the size and the owner.
- `size_bands`: each band's name, `min`, `max` and `owners`. Both ends are included. Leave `max` blank
  for no upper limit. Bands must not overlap. The sizes and names in the file are placeholders, so
  replace them with your own.

## Sample output

From `sample_data.csv` (40 rows). Trimmed here. The full report is in
`examples/sample_data_expected_output.md`.

```
# Segmentation Report

**Summary**
- Records in file: 40
- Records checked: 39
- Records flagged: 13
- Records not checked: 1
- Records that need a look: 5
- Checks skipped: None

## Band coverage
| Band | Range | Records | Owners listed | Result |
|---|---|---|---|---|
| Small | 1 to 49 | 12 | 2 | Pass |
| Enterprise | 1000 and up | 0 | 1 | Flag |

| Row | Record | Size | Owner | Failed checks |
|---|---|---|---|---|
| 13 | S-012 | 18 | Priya Nair | D: owner Priya Nair is not listed for Small |
| 19 | S-018 | (blank) | (blank) | A: no size; C: no owner |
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
