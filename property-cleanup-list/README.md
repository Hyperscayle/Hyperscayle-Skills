# Property Cleanup List

> **Goal:** Finds clutter in a CRM property list.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share an export of your CRM property
list (or custom fields), and it shows which properties no records use, which names look like
duplicates, which have no description, which names look temporary, and which nobody has edited for a
long time. Five checks, plain pass or flag, one line per property.

It reads the export, not the live system. It cannot see the reports, workflows, integrations or forms
that use a property, so a flag is a prompt to look, not a reason to delete. It gives no scores.

## What it does

| Check | What it flags |
|---|---|
| A. Unused | A records count of zero |
| B. Near-duplicate name | Two or more properties whose names match once capitals, spaces and punctuation are ignored (`job_title` and `Job Title`) |
| C. No description | A blank description |
| D. Temporary-looking name | A name with a whole word such as test, temp, old, copy or legacy (`Testimonial` does not match) |
| E. Not edited for a long time | A last edited date 365 days ago or more (exactly 365 is flagged) |

A row with a blank property name goes in "Rows not checked". A count or date that cannot be read, or a
date after the as of date, goes in "Rows that need a look" and nothing is guessed. A blank count or
blank date skips only the check that needs it.

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## Get your property list

You need a CSV with one row per property, for one object type at a time (contacts, companies or deals).
A name used on two objects is not a duplicate, and the skill cannot tell them apart, so export each
object on its own. The headers can be named anything, as long as CONFIG matches them. Dates must be
written YYYY-MM-DD.

**Required columns:** the property name and the description.

**Optional columns:** records count (whole numbers) and last edited date. Leave the matching CONFIG
entries blank to skip check A or E.

**HubSpot:** go to Settings, then Properties, pick the object and export the property list. HubSpot
does not give you a records count in that export, so add one from a report if you want check A.

**Salesforce:** export the field list for the object from Object Manager, or from a metadata report.
Add a records count from a report if you want check A.

If your tool exports dates in another format, change them to YYYY-MM-DD before sharing the file.

## Which preset to use

| Your export looks like | Set `platform` to |
|---|---|
| A HubSpot property export (`Name`, `Last Updated`) | `hubspot` |
| A Salesforce field list (`Field Name`, `Last Modified Date`) | `salesforce` |
| Your own headers | Leave blank and edit the values in CONFIG |

Both presets are starting points. The header names are unverified guesses, so rename them to match
your file.

## Adjust the config

All settings sit in the CONFIG block at the top of `SKILL.md`.

- `columns`: the header text for each column. Blank the records count or last edited entry to skip the check that needs it.
- `temporary_words`: the words that make a name look temporary. Add your own.
- `stale_days`: how long since the last edit before a property is flagged. Default 365. Set it to your own policy.
- `as_of_date`: set "today" for the check. Blank uses the real date.

## Sample output

From `sample_data.csv` (30 rows). Trimmed here to the summary and a few flagged rows. The full report
is in `examples/sample_data_expected_output.md`.

```
# Property Cleanup Report

**Summary**
- Rows in file: 30
- Rows checked: 29
- Rows flagged: 15
- Rows not checked: 1
- Rows that need a look: 3
- As of date: 2026-11-24
- Checks skipped: None

| Row | Property | Records with value | Failed checks |
|---|---|---|---|
| 4 | job_title | 7100 | B: near-duplicate of row 5 (Job Title) |
| 7 | industry_old | 0 | A: no records use this property; C: no description; D: temporary-looking name (old); E: last edited 800 days ago (limit 365) |
| 28 | notes_legacy | 300 | D: temporary-looking name (legacy); E: last edited 365 days ago (limit 365) |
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
