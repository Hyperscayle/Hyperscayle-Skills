# Pre-call Brief

> **Goal:** Turns your account notes into a one page call brief.

Most call prep is a scramble through the CRM, an inbox and a few old notes. Things get missed, and
sometimes a fact gets made up to fill a gap.

Pre-call Brief is a free Claude skill from [Hyperscayle](https://hyperscayle.com). Hand Claude what
you have on an account and get back a one page brief: who is involved, where things stand, what has
been said, what is still open, and what is missing. Every line comes from your material. Gaps are
marked, never filled.

## What it does

It sorts your material into a fixed brief:

| Section | What goes in it |
|---|---|
| Who is involved | People named in your material, with title and role if given |
| Where things stand | Stage, amount, expected close, owner, last contact |
| What has been said | Dated items, newest first |
| What is still open | Questions, requests and promises with no answer in the material |
| What is missing or does not match | Empty sections, conflicts between sources, unreadable values |
| Questions worth asking | Up to five, each closing a specific gap above it |

It adds nothing from outside your material: no company background, no news, no guesses about what the
client wants. If two sources disagree, it shows both. It does not score the account or predict the
call.

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/precall-brief/
```

Then paste your notes or drop an export into a chat and ask: "Brief me for my call with this
account."

## Get your data out

Any of these work, alone or mixed: pasted notes, an email thread, or a CSV with one or more rows for
the account.

### HubSpot
1. Go to **CRM > Deals** (or **Companies**) and filter to the account.
2. Add the columns Company name, Company owner, Deal Stage, Amount, Close Date and Last Activity
   Date.
3. Click **Export**, choose **CSV**.
4. Paste any notes or emails from the record's timeline beside it.

### Salesforce
1. Go to **Reports**, click **New Report**, and choose **Opportunities**.
2. Filter to the account. Add Account Name, Opportunity Owner, Stage, Amount, Close Date and Last
   Activity.
3. Click **Export**, choose **Details Only**, and pick **CSV**.
4. Paste any notes or emails from the activity timeline beside it.

### Marketo and Pardot
These tools hold people and their activity, not accounts. Copy the person's activity history into
the chat as notes, with dates.

Set `platform` in CONFIG to `hubspot` or `salesforce` to load the usual column names. The presets are
starting points. They have not been checked against a live account, so expect to rename columns.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls:

- **platform**: `hubspot` or `salesforce` to use a preset
- **call.who_we_are**: your company and role, one line
- **call.purpose**: what the call is for
- **call.as_of_date**: today, as `YYYY-MM-DD`. Blank uses the real date
- **stale_after_days**: how long without contact before the brief says "Quiet for N days"
- **fields**: the header names in your export

## Sample output

From `examples/01_notes_only` (trimmed):

```
## What is still open
- Quote for the 50 seat plan, promised 2026-11-03, no send recorded (notes)
- SSO question from Lee Park, 2026-11-10, no reply recorded (notes)
```

See `examples/` for two full briefs. All names in the examples are made up.

## Testing after edits

`examples/` holds the input and the exact brief each one should produce. After you change `SKILL.md`,
run each one and compare. See `examples/README.md`.

## Want this running every month?

This starter gives you a snapshot when you ask for one. Scaylr's AI agents for RevOps keep your
CRM data clean on a schedule.

[See Scaylr AI agents for RevOps](https://hyperscayle.com/what-we-do/scaylr-ai-agents-for-revops)

## License

[CC BY 4.0](LICENSE). Use it, change it, share it, even commercially. Just credit Hyperscayle
and link back here.
