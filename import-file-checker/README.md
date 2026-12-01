# Import File Checker

> **Goal:** Checks an export before an import or migration.

Most import problems are not found on load day. They are sitting in the file: blank required
fields, two records with the same email, dates and numbers nobody can read. They turn into rejected
rows, merged records and broken reports in the new system.

Import File Checker is a free Claude skill from [Hyperscayle](https://hyperscayle.com).
Hand Claude a CSV before you import it, or before a migration, and get back a clear list of what needs fixing, grouped by owner.

## What it does

It runs five checks on every record:

| Check | Flags a record when |
|---|---|
| A. Blank required field | A field you marked as required is blank |
| B. Duplicate key | Its email (or other key) also belongs to another record |
| C. Unreadable date | A date field is filled but cannot be read as a date |
| D. Unreadable number | A number field is filled but cannot be read as a number |
| E. Value not on list | A field has a value that is not on your approved list |

It also shows which fields have the most problems, so you know where to start. Blank keys go in a
separate "Rows that need a look" list. Every result is a simple pass or flag.

It checks that values can be read, not that they make sense. It does not check that every row uses
the same date format, and it does not compare the file with your new system.

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/import-file-checker/
```

Then drop an export into a chat and ask: "Is this file ready to import?"

## Get your data out

Export the object you plan to move (contacts, leads, companies or deals), with every field you
plan to map.

### HubSpot
1. Go to **CRM**, open the object and the view you want to check.
2. Click **Edit columns** and add every property you plan to move.
3. Click **Export**, choose **CSV**, and share the file.

### Salesforce
1. Go to **Reports**, click **New Report**, and choose the object (Leads, Contacts, Accounts or Opportunities).
2. Add every field you plan to move.
3. Click **Export**, choose **Details Only**, and pick **CSV**.

### Marketo
1. Go to **Lead Database**, open a smart list of the people to move, and click **Export**.
2. Include every field you plan to move.

### Pardot
1. Go to **Prospects**, open a list of the prospects to move, and click **Export**.
2. Include every field you plan to move.

Set `platform` in CONFIG to `hubspot`, `salesforce`, `marketo` or `pardot` to load the usual column
names for that tool. The presets are starting points. They have not been checked against a live
account, so expect to rename columns. Using something else? Any CSV works. Update the column names
in CONFIG.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls everything:

- **platform**: loads the usual column names for HubSpot, Salesforce, Marketo or Pardot
- **columns**: the header names for record name, owner and the key that must be unique
- **required_fields**: fields that must not be blank (turns on check A)
- **date_fields** and **number_fields**: fields that must be readable (checks C and D)
- **allowed_values**: approved values per field, such as your lifecycle stages (check E)
- **dates**: how to read dates like 03/04/2026

Start with the fields your new system will require. Add the rest as you map them.

## Sample output

From `examples/01_default` (trimmed):

```
**Summary**
- Rows in file: 10
- Records flagged: 6
- Records with no flags: 4
- Rows that need a look: 1

**Problems by field**
| Field | Records affected | Checks |
|---|---|---|
| Email | 3 | A, B |
| Create Date | 2 | C |
| Owner | 1 | A |

### Eli Park (2 of 4 records flagged)
| Record | Failed checks |
|---|---|
| Delta | B: "dup@example.test" also in row 6 |
| Delta Two | B: "DUP@example.test" also in row 5 |
```

All names in the sample data are made up.

## Testing after edits

`examples/` holds small CSVs with the exact report each one should produce. After you change
`SKILL.md`, run each one and compare. See `examples/README.md`.

## Want this running every week?

This starter gives you a snapshot when you ask for one. Scaylr's AI agents for RevOps keep your
CRM data clean on a schedule.

[See Scaylr AI agents for RevOps](https://hyperscayle.com/what-we-do/scaylr-ai-agents-for-revops)

## License

[CC BY 4.0](LICENSE). Use it, change it, share it, even commercially. Just credit Hyperscayle
and link back here.
