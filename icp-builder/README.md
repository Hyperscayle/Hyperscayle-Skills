# ICP Builder

> **Goal:** Writes down your ideal client profile as you state it: target industries, company size, regions, buyer roles, buying triggers and exclusions, plus the industries that appear in a company export.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a planning document or
a company export, and it returns one filled `icp_builder` block: the target industries, the company size,
the target regions, the buyer roles, the buying triggers, the exclusions and the industries that appear in
an export. It writes your ideal client profile down in one place so you can see what is stated, what is
missing and what disagrees.

Every value comes from what you shared. It does not look anything up, guess, calculate, improve your
wording, or recommend a profile. A gap stays blank and is listed. Two places that disagree are shown side
by side, never settled for you. It is guidance for writing the profile down, not an audit. It gives no
scores, makes no predictions and does no math on company size or market size. Company names, headcounts
and revenue in an export are not copied.

To check a company list against a profile you already stated, use `icp-lookalike`. To write down your
shared go-to-market context, use `shared-gtm-context`. To write down your metric definitions, use
`metrics-dictionary`.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| target_industries | The industries the material says the company sells to, in its words |
| company_size | How the material describes the size of the companies it targets, in its words |
| target_regions | The countries or regions the material says the company sells into, in its words |
| buyer_roles | The job titles or roles the material says buy or sign off, in its words |
| buying_triggers | What the material says makes a company ready to buy, in its words |
| exclusions | Who the material says the company does not sell to, in its words |
| industries_seen | The distinct values in the industry column of an export, A to Z |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a planning document, or both. Or share a CSV export of your companies with an industry
column. For one company at a time.

**HubSpot:** export companies with the Industry column.

**Salesforce:** export accounts with the Industry column.

An export only shows the industries the companies hold. It cannot show who you want to sell to, so every
key except `industries_seen` stays blank unless your notes cover it.

## Which preset to use

| Your export looks like | Set `platform` to | Industry column |
|---|---|---|
| HubSpot companies | `hubspot` | Industry |
| Salesforce accounts | `salesforce` | Industry |
| Notes or your own headers | Leave blank | |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Keep the block with the page that holds your go-to-market plan. Share it with sales, marketing and
RevOps, so everyone works from the same written profile.

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# ICP Builder: Larkfield Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

icp_builder:
  target_industries: "We sell to logistics and warehousing companies"
  company_size: "Our target is companies with 50 to 500 employees"
  target_regions: "We sell in the United States and Canada"

## Not in the material
- industries_seen
```

## Testing after edits

The `examples/` folder holds small inputs, each with an `expected_output.md`. After any change to
`SKILL.md`, run every example and compare the report with the expected file. See
`examples/README.md` for the config each one needs.

## Want this running every month?

This starter is a one-time snapshot. Scaylr's AI agents for RevOps keep your CRM data clean on a
schedule, so problems get caught while they are still small.

See how it works: https://hyperscayle.com/what-we-do/scaylr-ai-agents-for-revops

## License

CC BY 4.0. Use it, change it, share it, and credit Hyperscayle. See `LICENSE`.
