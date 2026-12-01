# Stale Engagement Check

> **Goal:** Finds people who have gone quiet.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share an export of your contacts or
leads, and it shows who has gone quiet, who never engaged at all, whose dates are in the wrong order,
who is quiet with no owner, and who is still marked active while quiet. Five checks, plain pass or
flag, one line per contact.

It reads the export, not the live records. It cannot tell what an engagement was or whether it
mattered, only when the last one was logged, who owns the record and what status it carries. It makes
no suggestions beyond what to fix first and gives no scores.

## What it does

| Check | What it flags |
|---|---|
| A. Gone quiet | A last engagement 90 days ago or more (exactly 90 is flagged) |
| B. Never engaged | A blank last engagement date on a person created 90 days or more ago, or with no create date |
| C. Dates out of order | A last engagement date before the create date |
| D. Quiet with no owner | A person flagged by A or B with a blank owner |
| E. Still marked active | A person flagged by A or B whose status is on your active list, such as Active, Open or Nurturing |

A row with a blank contact goes in "Rows not checked". A date that cannot be read, or that falls
after the as of date, goes in "Rows that need a look" and nothing is guessed.

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## Get your contact list

You need a CSV with one row per person. The headers can be named anything, as long as CONFIG matches
them. Dates must be written YYYY-MM-DD.

**Required columns:** the email (or other contact identifier) and the last engagement date.

**Optional columns:** create date, owner and status. Leave the matching CONFIG entries blank to skip
checks B and C (create date), D (owner) or E (status).

**HubSpot:** go to Contacts, open the view you want to audit, and export with Email, Last Engagement
Date, Create Date, Contact owner and Lead Status.

**Salesforce:** build a lead or contact report with Email, Last Activity, Created Date, Lead Owner
and Status, and export it.

**Marketo:** open Database, choose the smart list, and export the people with Email Address, Last
Interesting Moment Date, Created At, Lead Owner and Lead Status.

**Pardot:** open Prospects, choose the list, and export with Email, Last Activity, Created, Assigned
To and Status.

If your tool exports dates in another format, change them to YYYY-MM-DD before sharing the file.

## Which preset to use

| Your export looks like | Set `platform` to |
|---|---|
| A HubSpot contacts export (`Last Engagement Date`, `Contact owner`, `Lead Status`) | `hubspot` |
| A Salesforce lead or contact report (`Last Activity`, `Lead Owner`, `Status`) | `salesforce` |
| A Marketo people export (`Email Address`, `Last Interesting Moment Date`) | `marketo` |
| A Pardot prospects export (`Last Activity`, `Assigned To`) | `pardot` |
| Your own headers | Leave blank and edit the values in CONFIG |

All four presets are starting points. The header names are unverified guesses, so rename them to match
your file.

## Adjust the config

All settings sit in the CONFIG block at the top of `SKILL.md`.

- `columns`: the header text for each column. Blank the create date, owner or status entry to skip the checks that need it.
- `active_values`: the status words that mean a person is still being worked or nurtured. Add your own.
- `stale_days`: how many days without engagement counts as quiet. Default 90.
- `as_of_date`: set "today" for the check. Blank uses the real date.

## Sample output

From `sample_data.csv` (30 rows). Trimmed here to the summary and a few flagged rows. The full report
is in `examples/sample_data_expected_output.md`.

```
# Stale Engagement Report

**Summary**
- Rows in file: 30
- Rows checked: 29
- Rows flagged: 18
- Rows not checked: 1
- Rows that need a look: 4
- As of date: 2026-11-24
- Checks skipped: None

| Row | Contact | Last engaged | Owner | Failed checks |
|---|---|---|---|---|
| 3 | noah.bell@harbor.example | 2026-07-07 | Maya Ortiz | A: last engaged 140 days ago (limit 90); E: marked active but quiet (Active) |
| 4 | ava.cruz@northgate.example | 2026-04-28 | (none) | A: last engaged 210 days ago (limit 90); D: gone quiet and no owner; E: marked active but quiet (Nurturing) |
| 9 | lucas.ito@riverbend.example | 2026-08-26 | Jo Park | A: last engaged 90 days ago (limit 90) |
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
