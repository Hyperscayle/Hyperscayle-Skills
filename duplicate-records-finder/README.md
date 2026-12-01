# Duplicate Records Finder

> **Goal:** Finds likely duplicate records.

Two records for the same person split their history, double your counts and send the same email
twice. They pile up quietly, and nobody wants to find them by scrolling a spreadsheet.

Duplicate Records Finder is a free Claude skill from [Hyperscayle](https://hyperscayle.com).
Hand Claude a contact, lead or company export and get back a list of likely duplicate groups,
with the rows in each so you can review them.

## What it does

It runs five match checks across the whole file:

| Check | Matches records that share |
|---|---|
| A. Same email | An email address, ignoring capitals and spaces |
| B. Same phone | A phone number, ignoring formatting and a country code |
| C. Same name and company | A name and a company, ignoring punctuation and endings like Inc or LLC |
| D. Same domain | A website domain, ignoring `www`, `https://` and page paths (for company files) |
| E. Same company name | A company name, ignoring punctuation and endings like Inc or LLC (for company files) |

Records that match on any check land in one group. A phone number with too few digits goes in a
separate "Rows that need a look" list instead of being guessed.

It finds likely duplicates only. It does not merge anything, and it does not tell you which record
to keep. Close but not identical spellings (like "Jon" and "John") are not matched.

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/duplicate-records-finder/
```

Then drop an export into a chat and ask: "Find the duplicates in this file."

## Get your data out

You need one row per record with at least an email or a phone. A name, company and owner help.

### HubSpot
1. Go to **CRM > Contacts** (or **Companies**) and open the view you want to check.
2. Click **Edit columns** and add: Email, Phone Number, Company Name and Contact owner.
3. Click **Export**, choose **CSV**, and share the file.

### Salesforce
1. Go to **Reports**, click **New Report**, and choose **Leads** (or **Contacts**, or **Accounts**).
2. Add the name, email, phone, company and owner columns.
3. Click **Export**, choose **Details Only**, and pick **CSV**.

### Marketo
1. Go to **Lead Database**, open a smart list, and click **Export**.
2. Include email, phone, company and the lead owner.

### Pardot
1. Go to **Prospects**, open a list, and click **Export**.
2. Include email, phone, company and the assigned user.

Set `platform` in CONFIG to `hubspot`, `salesforce`, `marketo` or `pardot` to load the usual column
names for that tool. The presets are starting points. They have not been checked against a live
account, so expect to rename columns. HubSpot, Marketo and Pardot exports usually have first and
last name in separate columns. Add one full name column to turn on check C. Using something else?
Any CSV works. Update the column names in CONFIG.

For a file of companies, turn off `email`, `name` and `company`, and set `domain` and `company_name`.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls everything:

- **platform**: loads the usual column names for HubSpot, Salesforce, Marketo or Pardot
- **columns**: the header names for each check. A blank name turns that check off
- **company_suffixes**: endings ignored when comparing company names (Inc, LLC and so on)

## Sample output

From `examples/01_default` (trimmed):

```
**Summary**
- Rows in file: 10
- Records in duplicate groups: 7
- Duplicate groups: 3
- Rows that need a look: 1

### Group 1: 3 records, matched on email
| Row | Record | Owner | Matched on |
|---|---|---|---|
| 2 | Ann Lee | Dana Cole | email |
| 3 | Anne Lee | Dana Cole | email |
| 11 | Ann Lee | Eli Park | email |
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
