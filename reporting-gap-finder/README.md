# Reporting Gap Finder

> **Goal:** Audits a report inventory.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share a list of your CRM reports, and
it shows which are orphaned, stale, undocumented or duplicated, and which topics have no report at
all. Six checks, plain pass or flag, one line per report.

It reads the inventory, not the reports. It cannot tell whether a report is correct, only whether it
is listed, owned, described and recently run. It makes no suggestions and gives no scores.

## What it does

| Check | What it flags |
|---|---|
| A. No owner | A report with nobody named, so nobody will fix it when it breaks |
| B. Not run recently | A report with no run date, or last run more than `stale_days` ago (default 90) |
| C. No description | A report with nothing saying what it answers |
| D. Duplicate report name | Two or more reports sharing a name (case and extra spaces ignored) |
| E. Not on a dashboard | A report that sits on no dashboard |
| F. Required topic with no report | A topic you list (pipeline, forecast and so on) that no report name or description covers |

Blank, unreadable and future values are kept apart. A blank owner, description or dashboard is a
flag. A last run date that cannot be read, or that falls after the as of date, goes in a "Rows that
need a look" table, and only check B is skipped. Nothing is guessed.

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## Get your report list

You need a CSV with one row per report. The headers can be named anything, as long as CONFIG matches
them.

**Required column:** the report name.

**Optional columns:** owner, last run date, description, dashboard. Leave the matching CONFIG entries
blank to skip checks A, B, C or E. Dates must be written YYYY-MM-DD.

**HubSpot:** go to Reporting, then Reports, and export the report library from the table view. The
export does not include a last run date or a description, so the HubSpot preset skips checks B and C.

**Salesforce:** go to Reports, choose All Reports, and export the list view with the columns you want
(add Last Run Date and Description from the list view settings). The list does not show dashboards,
so the Salesforce preset skips check E.

**Marketo and Pardot:** not applicable. A report inventory is not a leads, score or send export, so
there is no preset for either.

## Which preset to use

| Your report list looks like | Set `platform` to |
|---|---|
| A HubSpot reports library export (`Name`, `Created By`, `Dashboards`) | `hubspot` |
| A Salesforce reports list view (`Report Name`, `Created By`, `Last Run Date`, `Description`) | `salesforce` |
| Your own headers | Leave blank and edit the values in CONFIG |

Both presets are starting points. The header names are unverified guesses, so rename them to match
your file.

## Adjust the config

All settings sit in the CONFIG block at the top of `SKILL.md`.

- `columns`: the header text for each column. Blank the owner, last run, description or dashboard
  entry to skip check A, B, C or E.
- `stale_days`: how many days since the last run before a report is flagged. A report last run
  exactly this many days ago passes.
- `required_topics`: each topic and the phrases that count as covering it. Set it to `{}` to skip
  check F.
- `as_of_date`: leave blank for today.

## Sample output

From `sample_data.csv` (31 rows). Trimmed here to the summary and a few flagged rows. The full report
is in `examples/sample_data_expected_output.md`.

```
# Reporting Gap Finder Report

**Summary**
- Rows in file: 31
- Rows checked: 30
- Rows flagged: 9
- Rows not checked: 1
- Rows that need a look: 2
- Topics with no report: 1 of 5
- As of date: 2026-11-24
- Checks skipped: None

## Flagged rows
| Row | Report | Owner | Failed checks |
|---|---|---|---|
| 7 | Win Rate by Source | Ben Ortiz | B: last run 2026-08-20, 96 days ago (limit 90); E: not on any dashboard |
| 14 | Webinar Attendees | Cara Lim | B: no run date logged; E: not on any dashboard |
| 18 | Renewals Due 90 Days | Eli Park | D: same name as row 19 |

## Topic gaps
| Topic | Phrases searched |
|---|---|
| churn | churn, retention |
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
