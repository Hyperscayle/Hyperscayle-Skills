# Segment Rule Check

> **Goal:** Audits segments and lists.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share an export of your CRM segments
or lists, and it shows which have no owner, no rule, a duplicate name or rule, no members, or no recent
edit. Six checks, plain pass or flag, one line per segment.

It reads the segment library, not the segments. It cannot tell whether a rule is correct, only whether
the segment is owned, has a rule, is unique, has members and was edited recently. It makes no
suggestions and gives no scores.

## What it does

| Check | What it flags |
|---|---|
| A. No owner | A segment with nobody named, so nobody will fix it when it breaks |
| B. No rule | A segment with a blank rule. Static or manual lists are exempt, because they have no rule |
| C. Duplicate segment name | Two or more segments sharing a name (case and extra spaces ignored) |
| D. Duplicate rule | Two or more segments with the same rule under different names |
| E. No members | A segment with a member count of 0 |
| F. Not edited recently | A segment with no edit date, or last edited more than `stale_days` ago (default 365) |

Blank, unreadable and future values are kept apart. A blank owner, rule or edit date is a flag. A
member count or edit date that cannot be read, or an edit date after the as of date, goes in a "Rows
that need a look" table, and only the check that needs that value is skipped. Nothing is guessed.

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## Get your segment list

You need a CSV with one row per segment or list. The headers can be named anything, as long as CONFIG
matches them.

**Required column:** the segment name.

**Optional columns:** owner, type, rule, member count, last edited date. Leave the matching CONFIG
entries blank to skip checks A, B, D, E or F. Dates must be written YYYY-MM-DD. Member counts must be
plain whole numbers.

**HubSpot:** go to Contacts, then Lists, and export the list table with the columns you want. The
export has no rule column, so the HubSpot preset skips checks B and D.

**Salesforce:** go to the list views for the object you care about and export the list of views. The
export has no type or member count column, so the Salesforce preset skips check E and cannot exempt
static lists from check B.

**Marketo:** open the smart lists in Marketing Activities and export them with their rules and member
counts.

**Pardot:** go to Marketing, then Segmentation, then Lists, and export with rules and total members.

## Which preset to use

| Your segment list looks like | Set `platform` to |
|---|---|
| A HubSpot lists export (`List name`, `Created by`, `List type`, `Size`, `Last updated`) | `hubspot` |
| A Salesforce list view export (`List View Name`, `Created By`, `Filter Criteria`, `Last Modified Date`) | `salesforce` |
| A Marketo smart list export (`Smart List Name`, `Created By`, `Smart List Rules`, `Member Count`, `Updated At`) | `marketo` |
| A Pardot lists export (`List Name`, `Created By`, `List Type`, `Rules`, `Total Members`, `Updated At`) | `pardot` |
| Your own headers | Leave blank and edit the values in CONFIG |

All four presets are starting points. The header names are unverified guesses, so rename them to match
your file.

## Adjust the config

All settings sit in the CONFIG block at the top of `SKILL.md`.

- `columns`: the header text for each column. Blank the owner, type, rule, members or last edited
  entry to skip the checks that need it.
- `static_values`: the type values that count as a static list (default `static` and `manual`). A
  static list may have a blank rule.
- `stale_days`: how many days since the last edit before a segment is flagged. A segment edited
  exactly this many days ago passes.
- `as_of_date`: leave blank for today.

## Sample output

From `sample_data.csv` (30 rows). Trimmed here to the summary and a few flagged rows. The full report
is in `examples/sample_data_expected_output.md`.

```
# Segment Rule Report

**Summary**
- Rows in file: 30
- Rows checked: 29
- Rows flagged: 13
- Rows not checked: 1
- Rows that need a look: 2
- As of date: 2026-11-24
- Checks skipped: None

## Flagged rows
| Row | Segment | Owner | Failed checks |
|---|---|---|---|
| 8 | Promo 2023 | Ben Ortiz | E: no members; F: last edited 2024-02-14, 1014 days ago (limit 365) |
| 10 | Hot Leads | Cara Lim | C: same name as row 11 |
| 12 | Enterprise Accounts | Cara Lim | D: same rule as row 13 |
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
