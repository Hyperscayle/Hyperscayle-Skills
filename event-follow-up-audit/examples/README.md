# Examples

Each folder holds an `input.csv` and an `expected_output.md`. These are the regression tests. Rerun
all of them after any edit to `SKILL.md`.

The expected files cover the report only. They leave out the closing sentences and the "What the full
version does" section.

| Folder | Config | What it tests |
|---|---|---|
| `01_each_check` | Default | Every check firing at least once, plus rows that pass |
| `02_unreadable_and_blank` | Default | Blank values, unreadable dates and statuses, a follow-up before the event or after the as of date, a future event, a blank-email row not checked |
| `03_hubspot` | `platform: hubspot` | The HubSpot preset and its headers |
| `04_salesforce` | `platform: salesforce` | The Salesforce preset and its headers, with a `No show` status |
| `05_marketo` | `platform: marketo` | The Marketo preset and its headers, with a `Cancelled` status that skips checks B and C |
| `06_pardot` | `platform: pardot` | The Pardot preset and its headers |
| `07_columns_not_set` | Default, with `event`, `event_date`, `status`, `owner` and `follow_up` blank | Skipped checks A, B, C and E, shown as `Skipped` in the table and named in the summary. Check D still runs on the email alone, and a row with a blank email is not checked |
| `sample_data_expected_output.md` | Default | The report for `../sample_data.csv` (30 rows, 14 flagged) |

For 07, the input has only an email column and a notes column, so set those CONFIG entries to blank
before running it.

The four preset examples need `platform` set. The headers in those presets are unverified, so a live
export may need them renamed. The presets use a last contact or last activity column as the follow-up
date, which is an approximation of a first follow-up.
