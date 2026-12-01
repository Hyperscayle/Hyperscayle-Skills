# Draft Check Against a Brief

> **Goal:** Checks a written draft against a brief you state.

A draft can read well and still miss the point: a promised answer left out, a banned phrase left in,
a price nobody approved. Reading it again by eye misses these.

Draft Check Against a Brief is a free Claude skill from [Hyperscayle](https://hyperscayle.com). State
what the draft has to do, paste the draft, and get back a pass or flag on five things. Every finding
quotes your draft. Nothing is rewritten and nothing is scored.

## What it does

| Check | Flags when |
|---|---|
| A. Points to cover | A point you listed is not in the draft |
| B. Words to avoid | A word, phrase or character you listed appears in the draft |
| C. Length | The draft has more words than your maximum or fewer than your minimum |
| D. Required parts | A part you listed, such as a subject line or sign off, is missing |
| E. Facts not in the brief | The draft holds a number, price, date or name your brief did not allow |

It checks only the rules you wrote. It does not judge tone or quality, and it never offers a
replacement sentence. A check with no rules set is shown as `Not checked`.

## Install it in Claude

**Claude.ai or the Claude desktop app**
1. Download this folder as a ZIP.
2. In Claude, open **Settings**, go to **Capabilities**, and make sure code execution is on.
3. Under **Skills**, upload the ZIP.

**Claude Code**
Copy this folder into your skills folder:
```
~/.claude/skills/draft-check-against-brief/
```

Then paste your brief and your draft into a chat and ask: "Check this draft against my brief."

## Write your brief

Plain sentences work. Claude turns them into the lists below and shows them at the top of the report
so you can correct them. You can also fill in the CONFIG block yourself.

- **Goal and audience**: one line each
- **Points to cover**: one short phrase per point
- **Words to avoid**: words, phrases or characters, such as an em dash
- **Length**: a maximum, a minimum, or both
- **Required parts**: for example a subject line, or a sign off with your name
- **Allowed facts**: the numbers, prices, dates and names the draft may use

This skill reads text, so there is no CRM export and no HubSpot, Salesforce, Marketo or Pardot setup.

## Adjust the config

Open `SKILL.md`. The CONFIG block at the top controls:

- **goal** and **audience**: shown at the top of the report
- **sender**: counted as an allowed name in check E
- **as_of_date**: the date on the report, as `YYYY-MM-DD`. Blank uses the real date
- **must_cover**, **must_avoid**, **required_parts**, **allowed_facts**: your lists
- **max_words** and **min_words**: whole numbers. A draft with exactly that many words passes

## Sample output

From `examples/01_follow_up_email` (trimmed):

```
| Check | Result | Detail |
|---|---|---|
| A. Points to cover | Flag | 2 of 3 covered |
| B. Words to avoid | Flag | 1 found |
| C. Length | Pass | 56 words, limit 120 |
| D. Required parts | Flag | 1 of 2 present |
| E. Facts not in the brief | Flag | 1 found |
```

See `examples/` for two full reports. All names in the examples are made up.

## Testing after edits

`examples/` holds the input and the exact report each one should produce. After you change
`SKILL.md`, run each one and compare. See `examples/README.md`.

## Want this running every month?

This starter gives you a snapshot when you ask for one. Scaylr's AI agents for RevOps keep your
CRM data clean on a schedule.

[See Scaylr AI agents for RevOps](https://hyperscayle.com/what-we-do/scaylr-ai-agents-for-revops)

## License

[CC BY 4.0](LICENSE). Use it, change it, share it, even commercially. Just credit Hyperscayle
and link back here.
