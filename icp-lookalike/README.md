# ICP Lookalike

> **Goal:** Checks companies against an ideal client profile you state.

Most company lists, whether from the CRM, a purchased list or an event, are full of accounts you
would never sell to. Nobody checks the list against the profile before the team starts working it.

ICP Lookalike is a free Claude skill from [Hyperscayle](https://hyperscayle.com). Hand Claude a
company list and get back which companies miss the profile you state, and which ones fit.

## What it does

It checks every company against an ideal client profile you write in CONFIG:

| Check | Flags a company when |
|---|---|
| A. Industry not in the target list | The industry is not one of your target industries |
| B. Employees outside the band | Employees are fewer than 50 or more than 1,000 |
| C. Country not in the target list | The country is not one of your target countries |
| D. Revenue under the minimum | Annual revenue is less than 5,000,000 |
| E. On the do-not-target list | The company is on your do-not-target list |

Every profile value is a placeholder. Set your own. Leave a setting empty and that check is skipped.

This is a match to the profile you wrote, not a prediction of who will buy. The skill does not score
or rank companies. It guesses nothing: a number it cannot read goes into a "Rows that need a look"
table, and only the check that needs it is skipped. Blank values are listed as "Not checked".

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/icp-lookalike/
```

Then drop an export into a chat and ask: "Which of these companies fit our ideal client profile?"

## Get your data out

You need one row per company with five columns: name, industry, employees, country and annual
revenue.

### HubSpot
1. Go to **CRM > Companies**.
2. Add the columns Company name, Industry, Number of employees, Country/Region and Annual Revenue.
3. Click **Export**, choose **CSV**.

### Salesforce
1. Go to **Reports**, click **New Report**, and choose **Accounts**.
2. Add Account Name, Industry, Employees, Billing Country and Annual Revenue.
3. Click **Export**, choose **Details Only**, and pick **CSV**.

Marketo and Pardot export people, not companies. Export the company or account list from your CRM
instead.

Set `platform` in CONFIG to `hubspot` or `salesforce` to load the usual column names for that tool.
The presets are starting points. They have not been checked against a live account, so expect to
rename columns. Using something else? Any CSV works. Update the column names in CONFIG.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls everything:

- **columns**: the header names in your export
- **profile**: target industries, employee limits, target countries, revenue minimum and the
  do-not-target list
- **platform**: `hubspot` or `salesforce` to use a preset

Industry, country and do-not-target names must match exactly, ignoring upper and lower case. `USA`
does not match `United States`.

## Sample output

From `examples/01_each_check` (trimmed):

```
## Companies that miss the profile
| Company | Industry | Employees | Country | Failed checks |
|---|---|---|---|---|
| Giant Systems | Software | 1001 | United States | B: 1,001 employees, over 1,000 |
| Oak Retail | Retail | 300 | United States | A: industry is Retail |
| Pine Foods | Manufacturing | 40 | Mexico | A: industry is Manufacturing; B: 40 employees, under 50; C: country is Mexico; D: revenue 2,000,000, under 5,000,000 |
```

See `examples/sample_data_expected_output.md` for a full report. All names in the sample data are
made up.

## Testing after edits

`examples/` holds small CSVs with the exact report each one should produce. After you change
`SKILL.md`, run each one and compare. See `examples/README.md`.

## Want this running every month?

This starter gives you a snapshot when you ask for one. Scaylr's AI agents for RevOps keep your
CRM data clean on a schedule.

[See Scaylr AI agents for RevOps](https://hyperscayle.com/what-we-do/scaylr-ai-agents-for-revops)

## License

[CC BY 4.0](LICENSE). Use it, change it, share it, even commercially. Just credit Hyperscayle
and link back here.
