# Send List Hygiene

> **Goal:** Cleans an email send list before you send.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share an export of an email send
list, and it shows which contacts have an invalid address, a duplicate, a shared inbox like info@, a
suppressed status, or no first name. Five checks, plain pass or flag, one line per contact.

It reads the export, not the live records. It cannot tell whether an address really exists or will
deliver, only whether it looks right, repeats, is a shared inbox, or is marked as suppressed. It makes
no suggestions beyond what to fix first and gives no scores.

## What it does

| Check | What it flags |
|---|---|
| A. Invalid email format | An address that cannot be right: no `@`, two addresses in one cell, spaces, a missing domain dot, a one letter ending |
| B. Duplicate | The same address on more than one row (case and extra spaces ignored). Each row names the other rows |
| C. Role address | A shared inbox such as `info@`, `sales@` or `support@`, matched on the part before the `@` |
| D. Suppressed | A contact whose status says unsubscribed, opted out, bounced, a spam complaint or do not email |
| E. No first name | A blank first name, so a greeting would read wrong |

A row with a blank email goes in "Rows not checked". A blank status passes check D, because blank
usually means no opt out was recorded.

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## Get your send list

You need a CSV with one row per contact. The headers can be named anything, as long as CONFIG matches
them.

**Required column:** the email address.

**Optional columns:** first name and an email status or opt out column. Leave the matching CONFIG
entries blank to skip checks D or E.

**HubSpot:** go to Contacts, open the list or view you plan to send to, and export with Email, First
Name and Unsubscribed from all email.

**Salesforce:** build a lead or contact report for the campaign audience, with Email, First Name and
Email Opt Out, and export it.

**Marketo:** open the smart list or program you plan to send to, and export the people with Email
Address, First Name and Unsubscribed.

**Pardot:** open the list or segmentation list and export its prospects with Email, First Name and
Opted Out.

## Which preset to use

| Your send list looks like | Set `platform` to |
|---|---|
| A HubSpot contacts export (`Email`, `First Name`, `Unsubscribed from all email`) | `hubspot` |
| A Salesforce lead or contact report (`Email`, `First Name`, `Email Opt Out`) | `salesforce` |
| A Marketo people export (`Email Address`, `First Name`, `Unsubscribed`) | `marketo` |
| A Pardot prospects export (`Email`, `First Name`, `Opted Out`) | `pardot` |
| Your own headers | Leave blank and edit the values in CONFIG |

All four presets are starting points. The header names are unverified guesses, so rename them to match
your file.

## Adjust the config

All settings sit in the CONFIG block at the top of `SKILL.md`.

- `columns`: the header text for each column. Blank the first name or status entry to skip check E or D.
- `suppressed_values`: the status words that mean a contact should not be emailed. Add your own.
- `role_addresses`: the part before the `@` that marks a shared inbox. Add or remove words to suit.

## Sample output

From `sample_data.csv` (30 rows). Trimmed here to the summary and a few flagged rows. The full report
is in `examples/sample_data_expected_output.md`.

```
# Send List Report

**Summary**
- Rows in file: 30
- Rows checked: 29
- Rows flagged: 14
- Rows not checked: 1
- Checks skipped: None

| Row | Email | First name | Status | Failed checks |
|---|---|---|---|---|
| 3 | ben.lowry@brightpath.io | Ben | Subscribed | B: duplicate of row 31 |
| 4 | info@harborlogistics.com | (none) | Subscribed | C: role address (info); E: no first name |
| 6 | dev.patel@northgate.co | Dev | Unsubscribed | D: suppressed status (Unsubscribed) |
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
