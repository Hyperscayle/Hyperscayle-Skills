# Account Risk Flags

> **Goal:** Flags accounts that may be at risk of leaving, grouped by owner.

Clients rarely leave without a sign. The renewal gets close and nobody has called in two months.
Usage falls off. Support tickets pile up. Only one person at the account has ever heard from you.
Each sign sits in a different system, so nobody sees them together.

Account Risk Flags is a free Claude skill from [Hyperscayle](https://hyperscayle.com). Hand Claude an
account export and get back which clients show warning signs, grouped by owner.

## What it does

It runs five checks on every active account:

| Check | Flags an account when |
|---|---|
| A. Renewing soon with no recent contact | It renews within 90 days and you have not been in touch for more than 30 days, or ever |
| B. Renewal date passed | The renewal date is in the past and the account is still marked active |
| C. Usage down | Usage over the last 30 days fell more than 30% against the 30 days before |
| D. Open tickets | It has more than 3 open support tickets |
| E. Too few contacts | It has fewer than 2 contacts on file |

All the numbers (90, 30, 30%, 3 and 2) are in CONFIG. They are placeholders. Set your own. Skip check C
by leaving the usage columns blank.

These are signs in the data. The skill does not say who will leave, and it does not score or rank
accounts. It guesses nothing: a value it cannot read goes into a "Rows that need a look" table, and
only the check that needs it is skipped. A blank value just skips that check.

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/account-risk-flags/
```

Then drop an export into a chat and ask: "Which of our clients look like they are at risk?"

## Get your data out

You need an export of accounts with an owner, a status, a renewal date, a last contact date, a count of
linked contacts, and a count of open tickets. Usage for the last 30 days and the 30 days before is
optional. Several of these are custom fields in most accounts, so add them to the export.

### HubSpot
1. Go to **CRM > Companies** and open the view you want to check.
2. Click **Edit columns** and add: Company name, Company owner, Lifecycle Stage, Last Contacted,
   Number of Associated Contacts, and your renewal date, open tickets and usage fields.
3. Click **Export**, choose **CSV**.

### Salesforce
1. Go to **Reports**, click **New Report**, and choose **Accounts**.
2. Add Account Name, Account Owner, Type and Last Activity, plus your renewal date, contact count,
   open cases and usage fields (usually custom or roll-up fields).
3. Click **Export**, choose **Details Only**, and pick **CSV**.

Marketo and Pardot are not covered here, because accounts live in the CRM.

Set `platform` in CONFIG to `hubspot` or `salesforce` to load the usual column names for that tool.
The presets are starting points. They have not been checked against a live account, so expect to
rename columns. Using something else? Any CSV works. Update the column names in CONFIG.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls everything:

- **columns**: the header names in your export. Leave the usage columns blank to skip check C
- **inactive_statuses**: the statuses that mean a client is already gone
- **thresholds**: the renewal window, days without contact, usage drop, ticket limit and contact minimum
- **dates**: the date the checks treat as today, and how to read dates like 03/04/2026

## Sample output

From `examples/01_each_check` (trimmed):

```
### Dana Cole (3 of 4 active accounts flagged)
| Account | Status | Failed checks |
|---|---|---|
| Birch Ltd | Active | A: renews in 26 days, last contact 45 days ago |
| Cedar Inc | Active | B: renewal date passed 14 days ago |
| Knoll Co | Active | A: renews in 90 days, last contact 84 days ago |

### Eli Park (2 of 5 active accounts flagged)
| Account | Status | Failed checks |
|---|---|---|
| Delta LLC | Active | D: 4 open tickets |
| Ember Co | Active | C: usage down 40% |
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
