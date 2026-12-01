# Enrichment Coverage Check

> **Goal:** Checks how well records are enriched.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share an export of your contacts,
companies or leads, and it shows which records have blank enrichment fields, which hold placeholder
values like n/a or unknown, which fields are filled in on too few records, which enrichment has gone
stale, and which records were never enriched. Five checks, plain pass or flag.

It reads the export, not the live system. It does not look anything up and it does not fill gaps. It
only reports what is blank, fake or old in the file. It gives no scores.

## What it does

| Check | What it flags |
|---|---|
| A. Missing enrichment fields | A record with one or more enrichment fields blank |
| B. Placeholder values | A field whose whole value is a placeholder such as `n/a` or `unknown` (`Unknown Soldier` is not one) |
| C. Low field coverage | A field filled in on fewer than 80% of checked records. Flags the field, not the record |
| D. Stale enrichment | A last enriched date 180 days ago or more (exactly 180 is flagged) |
| E. Never enriched | A blank last enriched date |

A row with a blank record value goes in "Rows not checked". A date that cannot be read, or is after
the as of date, goes in "Rows that need a look" and skips checks D and E for that row. Nothing is
guessed.

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## Get your export

You need a CSV with one row per record, for one kind of record at a time (contacts, companies or
leads). The headers can be named anything, as long as CONFIG matches them. Dates must be written
YYYY-MM-DD.

**Required columns:** a record ID (or name or email), and the enrichment fields you want checked.

**Optional column:** last enriched date. Leave it blank in CONFIG to skip checks D and E.

**HubSpot:** open the contact or company list, choose Export, and include the enrichment properties
and the last enriched date.

**Salesforce:** build a contact or account report with the enrichment fields and export it as CSV.

**Marketo:** export a smart list of leads with the enrichment fields.

**Pardot:** export a prospect list with the enrichment fields.

If your tool exports dates in another format, change them to YYYY-MM-DD before sharing the file.

## Which preset to use

| Your export looks like | Set `platform` to |
|---|---|
| HubSpot contacts | `hubspot_contacts` |
| HubSpot companies | `hubspot_companies` |
| Salesforce contacts | `salesforce_contacts` |
| Salesforce accounts | `salesforce_companies` |
| Marketo leads | `marketo_leads` |
| Pardot prospects | `pardot_prospects` |
| Your own headers | Leave blank and edit the values in CONFIG |

The presets are starting points. The header names are unverified guesses, so rename them to match
your file.

## Adjust the config

All settings sit in the CONFIG block at the top of `SKILL.md`.

- `columns`: the header text for the record and the last enriched date.
- `enrichment_fields`: the columns that should be filled in.
- `placeholder_values`: values that mean "nothing here". Add your own.
- `min_fill_percent`: the share of records that must fill a field. Default 80.
- `stale_days`: how old enrichment can be. Default 180. Set it to your own policy.
- `as_of_date`: set "today" for the check. Blank uses the real date.

## Sample output

From `sample_data.csv` (30 rows). Trimmed here to the summary and a few lines. The full report is in
`examples/sample_data_expected_output.md`.

```
# Enrichment Coverage Report

**Summary**
- Records in file: 30
- Records checked: 29
- Records flagged: 23
- Records not checked: 1
- Records that need a look: 1
- As of date: 2026-11-24
- Checks skipped: None

| Field | Filled in | Of | Coverage | Result |
|---|---|---|---|---|
| Phone | 23 | 29 | 79% | Flag |
| Industry | 22 | 29 | 75% | Flag |

| Row | Record | Failed checks |
|---|---|---|
| 9 | S-008 | A: missing Company Size; D: last enriched 228 days ago (limit 180) |
| 11 | S-010 | A: missing Phone; E: no enrichment date |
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
