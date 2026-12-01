# Products Not Owned

> **Goal:** Finds accounts missing products from a catalog you state.

Most CRMs record what each client account bought, but nobody lists what each account does not own.
Cross-sell gaps stay hidden until someone builds the list by hand.

Products Not Owned is a free Claude skill from [Hyperscayle](https://hyperscayle.com). Hand Claude an
account export with a products owned column and get back, for every account, the products it does
not own, plus which accounts break the rules you state.

## What it does

It checks every account against a product catalog and rules you write in CONFIG:

| Check | Flags an account when |
|---|---|
| A. Missing a core product | The account does not own a product you list as core |
| B. Add-on gap | The account owns a base product but not its add-on |
| C. Owns fewer than 2 products | The account owns fewer products than your minimum |
| D. Add-on without its base | The account owns an add-on but not the base product it needs |

It also lists every product each account does not own, and counts how many accounts lack each
product.

Every product name and rule is a placeholder. Set your own. Leave a setting empty and that check is
skipped.

This is a set of gaps against rules you wrote, not a prediction of who will buy. The skill does not
score or rank accounts. It guesses nothing: a product name that is not in your catalog goes into a
"Rows that need a look" table and is ignored by the checks. An account with a blank products cell is
listed as "Not checked".

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/products-not-owned/
```

Then drop an export into a chat and ask: "Which accounts are missing a product?"

## Get your data out

You need one row per account with two columns: the account name, and one cell that lists the
products the account owns, split by a single character such as `;`.

### HubSpot
1. Create a company property called Products Owned (checkbox type). Tick the products each company
   owns.
2. Go to **CRM > Companies**.
3. Add the columns Company name and Products Owned.
4. Click **Export**, choose **CSV**. Checkbox values export split by `;`.

### Salesforce
1. Create an Account field called Products Owned (multi-select picklist).
2. Go to **Reports**, click **New Report**, and choose **Accounts**.
3. Add Account Name and Products Owned.
4. Click **Export**, choose **Details Only**, and pick **CSV**. Picklist values export split by `;`.

Marketo and Pardot export people, not accounts. Export the account list from your CRM instead.

Set `platform` in CONFIG to `hubspot` or `salesforce` to load the usual column names for that tool.
The presets are starting points. They have not been checked against a live account, so expect to
rename columns. Using something else? Any CSV works. Update the column names and separator in
CONFIG.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls everything:

- **columns**: the header names in your export
- **separator**: the character that splits products inside the one cell
- **catalog**: every product you sell
- **core_products**: products every account should own
- **add_on_rules**: each add-on and the base product it needs
- **min_products**: the fewest products an account should own
- **platform**: `hubspot` or `salesforce` to use a preset

Product names must match your catalog exactly, ignoring upper and lower case and extra spaces.
`Analytic` does not match `Analytics`.

## Sample output

From `examples/01_each_check` (trimmed):

```
## Accounts with gaps
| Account | Owns | Does not own | Failed checks |
|---|---|---|---|
| Bravo Co | Platform | Analytics; Automation; Support Plus | B: has Platform, no Analytics; B: has Platform, no Automation; C: owns 1 product, under 2 |
| Charlie Co | Analytics; Automation | Platform; Support Plus | A: missing core product Platform; D: has Analytics, no Platform; D: has Automation, no Platform |
| Echo Co | Support Plus | Platform; Analytics; Automation | A: missing core product Platform; C: owns 1 product, under 2 |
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
