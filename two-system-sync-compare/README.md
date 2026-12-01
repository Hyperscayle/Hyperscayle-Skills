# Two-System Sync Compare

> **Goal:** Compares the same records across two systems.

When two systems are supposed to stay in sync, each one looks fine on its own. The trouble sits
on the seam: a contact in one tool and not the other, an owner that changed on one side, a phone
number that exists in only one place.

Two-System Sync Compare is a free Claude skill from [Hyperscayle](https://hyperscayle.com).
Hand Claude the same records exported from both systems and get back a clear list of where they
disagree, grouped by owner.

## What it does

It lines up the two files by a key (usually email) and runs five checks:

| Check | Flags a record when |
|---|---|
| A. In one system only | It is in one file and not the other |
| B. Values differ | A compared field has different values in the two systems |
| C. Same value, written differently | The values mean the same thing but are written differently (a phone number, a date format, capitals) |
| D. Key repeated within a system | The key appears more than once in one system, so it cannot be paired |
| E. Filled in one system, blank in the other | A field has a value in one system and nothing in the other |

By default it compares owner, phone, company, created date and (when both sides have it) full name.
You can add more fields. It also shows which fields have the most problems.

It shows where the two exports disagree. It does not say which one is right, and it does not fix
anything.

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/two-system-sync-compare/
```

Then drop both exports into a chat and ask: "Are these two systems in sync?"

## Get your data out

Export the same kind of record (contacts, leads or companies) from each system, with the same
people in scope, and include the key, owner and fields you want compared.

### HubSpot
1. Go to **CRM > Contacts** and open the view you want to check.
2. Click **Edit columns** and add: Email, Contact owner, Phone Number, Company Name and Create Date.
3. Click **Export**, choose **CSV**.

### Salesforce
1. Go to **Reports**, click **New Report**, and choose **Leads** (or **Contacts**).
2. Add Email, Lead Owner, Phone, Company, Created Date and Full Name.
3. Click **Export**, choose **Details Only**, and pick **CSV**.

### Marketo
1. Go to **Lead Database**, open a smart list, and click **Export**.
2. Include Email Address, lead owner, phone, company and created date.

### Pardot
1. Go to **Prospects**, open a list, and click **Export**.
2. Include email, assigned user, phone, company and created date.

For each side, set `platform` in CONFIG to `hubspot`, `salesforce`, `marketo` or `pardot` to load the
usual column names for that tool. The presets are starting points. They have not been checked
against a live account, so expect to rename columns. Using something else? Any CSV works. Update
the column names in CONFIG. The two files do not need matching column names.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls everything:

- **side_one** and **side_two**: a name for each system, its platform, its key column and the
  columns for owner, phone, company, created date and full name. A blank column is not compared
- **extra_fields**: any other field to compare, with a column for each side and a type
- **dates**: how to read dates like 03/04/2026

## Sample output

From `examples/02_hubspot_vs_salesforce` (trimmed):

```
**Summary**
- Rows in HubSpot: 5
- Rows in Salesforce: 5
- Keys in both systems: 4
- Keys flagged: 6
- Keys that match cleanly: 0
- Rows that need a look: 0

### Eli Park (3 of 3 keys flagged)
| Key | Record | Failed checks |
|---|---|---|
| c@example.test | c@example.test | B: Company differs (HubSpot "Cedar", Salesforce "Cedar Inc") |
| d@example.test | d@example.test | E: Phone filled in Salesforce, blank in HubSpot |
| e@example.test | e@example.test | A: only in HubSpot |
```

All names in the sample data are made up.

## Testing after edits

`examples/` holds small CSV pairs with the exact report each pair should produce. After you change
`SKILL.md`, run each one and compare. See `examples/README.md`.

## Want this running every week?

This starter gives you a snapshot when you ask for one. Scaylr's AI agents for RevOps keep your
CRM data clean on a schedule.

[See Scaylr AI agents for RevOps](https://hyperscayle.com/what-we-do/scaylr-ai-agents-for-revops)

## License

[CC BY 4.0](LICENSE). Use it, change it, share it, even commercially. Just credit Hyperscayle
and link back here.
