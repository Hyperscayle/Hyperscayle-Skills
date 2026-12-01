# Text Message Consent Check

> **Goal:** Checks text message consent records.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share an export of your contacts or
leads, and it shows who has a phone number and no text consent record, who is marked as consented with
no date, who opted out but is still marked as consented, whose consent record is old, and which status
values it does not recognise. Five checks, plain pass or flag, one line per contact.

It reads the export, not the live records. It cannot see how consent was collected, what the wording
was or what the rules are where your contacts live. It checks that the record is complete and
consistent. It is a data audit, not legal advice, and it gives no scores.

## What it does

| Check | What it flags |
|---|---|
| A. Phone but no consent status | A phone number on file and a blank consent status |
| B. Consented with no date | A consented status and a blank consent date |
| C. Opted out but still consented | An opt-out date and a consented status, unless the person agreed again after opting out |
| D. Old consent | A consented status with a consent date 730 days ago or more (exactly 730 is flagged) |
| E. Status not recognised | A status that is not on your consented, opted out or neutral lists |

A row with a blank contact goes in "Rows not checked". A date that cannot be read, or that falls after
the as of date, goes in "Rows that need a look" and nothing is guessed. The phone number is never
checked for format.

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## Get your contact list

You need a CSV with one row per person. The headers can be named anything, as long as CONFIG matches
them. Dates must be written YYYY-MM-DD.

**Required columns:** the email (or other contact identifier), the phone number and the text consent
status.

**Optional columns:** consent date and opt-out date. Leave the matching CONFIG entries blank to skip
checks B and D (consent date) or C (opt-out date).

**HubSpot:** go to Contacts, open the view you want to audit, and export with Email, Mobile Phone
Number, SMS Opt-in Status, SMS Consent Date and SMS Opt-out Date. These are usually custom
properties, so create them first if you do not track them yet.

**Salesforce:** build a lead or contact report with Email, Mobile, SMS Opt In, SMS Consent Date and
SMS Opt Out Date, and export it.

**Marketo:** open Database, choose the smart list, and export the people with Email Address, Mobile
Phone Number, SMS Opt-In, SMS Opt-In Date and SMS Opt-Out Date.

**Pardot:** open Prospects, choose the list, and export with Email, Phone, SMS Consent, SMS Consent
Date and SMS Opt Out Date.

If your tool exports dates in another format, change them to YYYY-MM-DD before sharing the file.

## Which preset to use

| Your export looks like | Set `platform` to |
|---|---|
| A HubSpot contacts export (`Mobile Phone Number`, `SMS Opt-in Status`) | `hubspot` |
| A Salesforce lead or contact report (`Mobile`, `SMS Opt In`) | `salesforce` |
| A Marketo people export (`Email Address`, `SMS Opt-In Date`) | `marketo` |
| A Pardot prospects export (`Phone`, `SMS Consent`) | `pardot` |
| Your own headers | Leave blank and edit the values in CONFIG |

All four presets are starting points. The header names are unverified guesses, so rename them to match
your file.

## Adjust the config

All settings sit in the CONFIG block at the top of `SKILL.md`.

- `columns`: the header text for each column. Blank the consent date or opt-out date entry to skip the checks that need it.
- `consented_values`, `opted_out_values`, `neutral_values`: the status words your tool uses for each group. Add your own.
- `consent_max_days`: how old a consent record can be before it is flagged. Default 730. Set it to your own policy.
- `as_of_date`: set "today" for the check. Blank uses the real date.

## Sample output

From `sample_data.csv` (30 rows). Trimmed here to the summary and a few flagged rows. The full report
is in `examples/sample_data_expected_output.md`.

```
# Text Message Consent Report

**Summary**
- Rows in file: 30
- Rows checked: 29
- Rows flagged: 10
- Rows not checked: 1
- Rows that need a look: 5
- As of date: 2026-11-24
- Checks skipped: None

| Row | Contact | Phone | Consent status | Failed checks |
|---|---|---|---|---|
| 4 | ava.cruz@northgate.example | 555-1003 | (none) | A: phone on file, no consent status |
| 6 | emma.fox@lakeside.example | 555-1005 | Opted in | C: opt-out dated 2026-08-26 but status is still consented (Opted in) |
| 28 | samuel.adler@kestrel.example | 555-1027 | Yes | B: marked consented, no consent date; C: opt-out dated 2026-11-04 but status is still consented (Yes) |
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
