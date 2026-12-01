# Lead Source Audit

> **Goal:** Finds blank, placeholder and off-list lead sources.

If "Paid Search", "paid search" and "Paid-Search" all sit in your source field, your channel report
splits one channel into three. Blank and "Unknown" values hide the rest. Every decision made from
source data is only as good as the field behind it.

Lead Source Audit is a free Claude skill from [Hyperscayle](https://hyperscayle.com).
Hand Claude a contact or lead export and get back a clear list of what needs fixing, grouped by owner.

## What it does

It runs five checks on every record:

| Check | Flags a record when |
|---|---|
| A. No source | The source is blank |
| B. Placeholder source | The source says something like Unknown, Other, N/A or TBD |
| C. Not on the allowed list | The source is not one of the values you approved (runs only if you set a list) |
| D. Inconsistent spelling | The same source is written more than one way, and this is the odd one out |
| E. No detail source | The source is filled in but the detail column is blank (runs only if the file has one) |

It also lists every source value it found with a count, so you can see the spread at a glance. When
two spellings tie for most common, it does not guess. It puts them in a separate "Rows that need a
look" list and asks you to pick one. Every result is a simple pass or flag.

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/lead-source-audit/
```

Then drop an export into a chat and ask: "Audit my lead source data."

## Get your data out

You need one row per record with an owner and a source. A source detail column is a bonus.

### HubSpot
1. Go to **CRM > Contacts** and open the view you want to check.
2. Click **Edit columns** and add: Contact owner, Original Source and Original Source Drill-Down 1.
   If your team uses its own source property, add that instead and change CONFIG.
3. Click **Export**, choose **CSV**, and share the file.

### Salesforce
1. Go to **Reports**, click **New Report**, and choose **Leads** (or **Contacts**).
2. Add the Lead Owner and Lead Source columns, plus a detail field if you have one.
3. Click **Export**, choose **Details Only**, and pick **CSV**.

### Marketo
1. Go to **Lead Database**, open a smart list, and click **Export**.
2. Include the lead owner, lead source, and a source detail field if you have one.

### Pardot
1. Go to **Prospects**, open a list, and click **Export**.
2. Include the assigned user and the Source field, plus a detail field if you have one.

Set `platform` in CONFIG to `hubspot`, `salesforce`, `marketo` or `pardot` to load the usual column
names for that tool. The presets are starting points. They have not been checked against a live
account, so expect to rename columns. Using something else? Any CSV works. Update the column names
in CONFIG.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls everything:

- **platform**: loads the usual column names for HubSpot, Salesforce, Marketo or Pardot
- **columns**: the header names for record name, owner, source and (optional) source detail
- **allowed_sources**: the values you approve. Set this to turn on check C and catch typos like "Referal"
- **placeholder_values**: values that mean nobody filled it in (Unknown, Other, N/A and so on)

## Sample output

From `examples/01_default` (trimmed):

```
**Summary**
- Rows in file: 15
- Distinct source values: 9
- Records flagged: 5
- Rows that need a look: 2

## Source values found
| Source value | Records | Notes |
|---|---|---|
| Paid Search | 2 | OK |
| paid search | 1 | Variant of Paid Search |
| Paid-Search | 1 | Variant of Paid Search |
| Trade Show | 1 | Spelling tie |
| Tradeshow | 1 | Spelling tie |
```

All names in the sample data are made up.

## Testing after edits

`examples/` holds small CSVs with the exact report each one should produce. After you change
`SKILL.md`, run each one and compare. Example 02 sets an allowed list. See `examples/README.md`.

## Want this running every week?

This starter gives you a snapshot when you ask for one. Scaylr's AI agents for RevOps keep your
CRM data clean on a schedule.

[See Scaylr AI agents for RevOps](https://hyperscayle.com/what-we-do/scaylr-ai-agents-for-revops)

## License

[CC BY 4.0](LICENSE). Use it, change it, share it, even commercially. Just credit Hyperscayle
and link back here.
