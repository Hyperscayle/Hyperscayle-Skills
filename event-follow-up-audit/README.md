# Event Follow-Up Audit

> **Goal:** Finds event attendees with no owner or follow-up.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share an export of your event
attendees or registrants, and it shows who has no owner, no follow-up logged, a late follow-up, a
duplicate registration, or no attendance status. Five checks, plain pass or flag, one line per
attendee.

It reads the export, not the live records. It cannot tell what a follow-up said or whether it was any
good, only whether one was logged, who owns it and how soon it came. It makes no suggestions and gives
no scores.

## What it does

| Check | What it flags |
|---|---|
| A. No owner | An attendee with nobody named, so nobody is on the hook to follow up |
| B. No follow-up logged | An attendee with no follow-up date, more than `follow_up_days` after the event (default 3) |
| C. Late follow-up | An attendee followed up more than `follow_up_days` after the event |
| D. Duplicate registration | The same person registered more than once for the same event (case and extra spaces ignored) |
| E. No attendance status | A row with a blank attendance status, so nobody knows if they came |

Checks B and C only run on people who came. A status of `attended` or `checked in` counts as came.
`registered`, `no show`, `no-show` and `cancelled` do not. Any other status goes in "Rows that need a
look".

Blank and unreadable values are kept apart. A blank owner, follow-up date or status is a flag or a
quiet skip. A date or status that cannot be read, or a follow-up dated before the event or after the as
of date, goes in "Rows that need a look", and only checks B and C are skipped. Nothing is guessed.

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## Get your attendee list

You need a CSV with one row per attendee or registrant. The headers can be named anything, as long as
CONFIG matches them.

**Required column:** the attendee's email (or another unique contact value).

**Optional columns:** event name, event date, attendance status, owner, first follow-up date. Leave
the matching CONFIG entries blank to skip checks A, B, C or E. Dates must be written YYYY-MM-DD.

**HubSpot:** go to Contacts, filter to the people who registered for the event, and export with the
columns you want. Event name, event date and attendance status usually need to be added as properties
first.

**Salesforce:** open the campaign, then Campaign Members, and export the member report with member
status, lead owner and last activity.

**Marketo:** open the program in Marketing Activities, go to its Members tab, and export with program
status and lead owner.

**Pardot:** open the campaign and export its prospects with status, assigned user and last activity.

**A first follow-up date is rarely a field.** Most tools hold a last contact or last activity date, not
the first follow-up after an event. The presets map to that nearest field, so the dates are an
approximation. If you can export the date of the first logged email, call or task after the event,
point `follow_up` at that column instead.

## Which preset to use

| Your attendee list looks like | Set `platform` to |
|---|---|
| A HubSpot contacts export (`Email`, `Event name`, `Event date`, `Attendance status`, `Contact owner`, `Last Contacted`) | `hubspot` |
| A Salesforce campaign members report (`Email`, `Campaign Name`, `Start Date`, `Member Status`, `Lead Owner`, `Last Activity`) | `salesforce` |
| A Marketo program members export (`Email Address`, `Program Name`, `Event Date`, `Program Status`, `Lead Owner`, `Last Activity Date`) | `marketo` |
| A Pardot campaign prospects export (`Email`, `Campaign`, `Event Date`, `Status`, `Assigned To`, `Last Activity`) | `pardot` |
| Your own headers | Leave blank and edit the values in CONFIG |

All four presets are starting points. The header names are unverified guesses, so rename them to match
your file.

## Adjust the config

All settings sit in the CONFIG block at the top of `SKILL.md`.

- `columns`: the header text for each column. Blank the event, event date, status, owner or follow-up
  entry to skip the checks that need it.
- `attended_values` and `not_attended_values`: the status words that mean someone came or did not.
- `follow_up_days`: how many days after the event a follow-up is expected. Exactly this many passes.
- `as_of_date`: leave blank for today.

## Sample output

From `sample_data.csv` (30 rows). Trimmed here to the summary and a few flagged rows. The full report
is in `examples/sample_data_expected_output.md`.

```
# Event Follow-Up Report

**Summary**
- Rows in file: 30
- Rows checked: 29
- Rows flagged: 14
- Rows not checked: 1
- Rows that need a look: 3
- As of date: 2026-11-24
- Checks skipped: None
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
