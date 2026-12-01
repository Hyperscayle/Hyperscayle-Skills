# Owner Handle Matcher

> **Goal:** Matches CRM owners to chat handles by email.

When a deal goes stale or a rep is on the hook for an alert, someone has to know who the owner is in
Teams or Slack. Most teams keep that map in their heads, so the gaps show up when the alert goes
nowhere.

Owner Handle Matcher is a free Claude skill from [Hyperscayle](https://hyperscayle.com). Hand Claude
a CRM owner export and a list of chat handles and get back who has a handle, who does not, and which
handles belong to no owner.

## What it does

It matches the two files by email address and runs four checks:

| Check | Flags when |
|---|---|
| A. Owner without a handle | An owner's email is not in the handle list |
| B. Handle without an owner | A handle's email is not the email of any owner |
| C. Email with more than one handle | One email is listed with two or more different handles |
| D. Handle used by more than one email | One handle is listed against two or more different emails |

It also lists every matched owner with the handle found.

The skill matches on email only. It does not look anyone up in Teams or Slack, and it does not guess
a handle from a name. A leading `@` is not removed, so `@ray` and `ray` are different handles. An
email that cannot be read goes into a "Rows that need a look" table. An owner with a blank email is
listed as "Not checked". An email with more than one handle is not matched, because the skill will not
pick one for you.

This is a match of two files, not a check of who is in your chat tool today. The skill does not score
or rank anyone.

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/owner-handle-matcher/
```

Then drop both files into a chat and ask: "Which owners have no chat handle?"

## Get your data out

You need two CSV files. The owners file lists your CRM owners with a name and an email. The handles
file has one row per person with an email and a chat handle.

### Owners from HubSpot
1. Go to **Settings > Users & Teams**.
2. Click **Export** and choose **CSV**. If you do not see an export button, copy the user list into a
   spreadsheet and save it as CSV.
3. Keep the name and email columns.

### Owners from Salesforce
1. Go to **Reports**, click **New Report**, and choose **Users**.
2. Add Full Name and Email.
3. Click **Export**, choose **Details Only**, and pick **CSV**.

### The handles list
Your handles file is not a CRM export. Build it from your directory or by hand, with two columns:
the work email and the handle. Slack and Teams admins can usually export a member list that includes
email. The steps differ by plan, so check your admin settings. Rename the columns to match CONFIG, or
change CONFIG to match your file.

Marketo and Pardot do not have CRM owners. Export the owner list from your CRM instead.

Set `platform` in CONFIG to `hubspot` or `salesforce` to load the usual owner column names for that
tool. The presets are starting points. They have not been checked against a live account, so expect
to rename columns. Using something else? Any CSV works. Update the column names in CONFIG.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls everything:

- **owners_columns**: the name and email headers in your owner export
- **handles_columns**: the email and handle headers in your handle list
- **platform**: `hubspot` or `salesforce` to use a preset for the owners file

Column names must match the header text exactly, ignoring upper and lower case and extra spaces.

## Sample output

From `examples/01_each_check` (trimmed):

```
## Emails with more than one handle
| Email | Handles | Handle rows |
|---|---|---|
| cara.lin@example.com | @cara; @clin | 4, 5 |

## Handles used by more than one email
| Handle | Emails | Handle rows |
|---|---|---|
| @sharedrep | dev.patel@example.com; eli.moss@example.com | 6, 7 |
```

See `examples/sample_data_expected_output.md` for a full report. The inputs are `sample_owners.csv`
and `sample_handles.csv`. All names in the sample data are made up.

## Testing after edits

`examples/` holds small CSV pairs with the exact report each pair should produce. After you change
`SKILL.md`, run each one and compare. See `examples/README.md`.

## Want this running every month?

This starter gives you a snapshot when you ask for one. Scaylr's AI agents for RevOps keep your
CRM data clean on a schedule.

[See Scaylr AI agents for RevOps](https://hyperscayle.com/what-we-do/scaylr-ai-agents-for-revops)

## License

[CC BY 4.0](LICENSE). Use it, change it, share it, even commercially. Just credit Hyperscayle
and link back here.
