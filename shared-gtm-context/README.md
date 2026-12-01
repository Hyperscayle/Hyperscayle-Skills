# Shared GTM Context

> **Goal:** Turns your notes or a CRM export into one filled settings block for the other skills.

A free Claude skill from [Hyperscayle](https://hyperscayle.com). Share your notes, a process doc or a
CRM export, and it returns one filled `gtm_context` block: your pipeline stages, stale threshold, size
bands, lead sources, owners and key definitions. Set them once, then paste them into the CONFIG of
the other Hyperscayle skills.

Every value comes from what you shared. It does not look anything up, guess, or recommend settings. A
gap stays blank and is listed. Two places that disagree are shown side by side, never settled for you.
It is guidance for collecting settings, not an audit. It gives no scores.

## What it fills

| Key | Filled from |
|---|---|
| company | The company named in the material |
| stages | A stage list given in an order (each marked open, won or lost) |
| stages_seen_unordered | The distinct stages in an export, A to Z, when no order is stated |
| stale_after_days | A stated number of days without activity |
| size_bands | Bands you state, with `max: ""` for "and up" |
| lead_sources | Sources listed in notes, or distinct values in the export |
| owners | Owners listed in notes, or distinct values in the export |
| definitions | `lead`, `mql`, `sql`, `opportunity`, `client`, only when the material defines them |
| fiscal_year_start | As written |

## Install

**Claude.ai or Claude desktop:** open Settings, then Capabilities, then Skills. Upload this folder
(or a zip of it).

**Claude Code:** copy this folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside
a project.

## What to share

Paste notes, a process doc, or both. Or share a CSV export. For one company at a time.

**HubSpot:** export your deals with the deal stage, deal owner and original source.

**Salesforce:** export an opportunity report with stage, opportunity owner and lead source.

**Marketo:** export a smart list of leads with lead source and lead owner. People exports have no stage.

**Pardot:** export a prospect list with source and assigned user. These have no stage either.

## Which preset to use

| Your export looks like | Set `platform` to |
|---|---|
| HubSpot deals | `hubspot` |
| Salesforce opportunities | `salesforce` |
| Marketo leads | `marketo` |
| Pardot prospects | `pardot` |
| Notes or your own headers | Leave blank |

The header names are unverified guesses, so rename them in `fields` to match your file.

## Using the block

Copy the values into the CONFIG of the skill you want to run, renaming keys to match that skill.
For example:

| Value | Useful in |
|---|---|
| stages | `deal-velocity`, `stage-and-status-match`, `funnel-conversion-audit` |
| stale_after_days | `stale-engagement-check`, `precall-brief` |
| size_bands | `segmentation-check` |
| lead_sources | `lead-source-audit` |
| owners | `owner-handle-matcher` |

## Sample output

From the notes in `examples/01_notes_only`. Trimmed here.

```
# GTM Context: Acme Cloud Services

**Prepared:** 2026-11-24
**Based on:** pasted notes

gtm_context:
  stale_after_days: 21
  size_bands:
    - { name: "Small", min: 1, max: 49 }
    - { name: "Enterprise", min: 250, max: "" }
  lead_sources: ["Event", "Outbound", "Referral", "Website"]

## Not in the material
- definitions.lead
- definitions.sql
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
