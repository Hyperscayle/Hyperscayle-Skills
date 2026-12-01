# Test examples

Each folder holds the material to share (`input.txt` or `input.csv`, sometimes both), the CONFIG
values to set, and the exact brief the skill should produce (`expected_output.md`). Run every example
after you edit `SKILL.md`. If the brief does not match, the edit changed behavior.

The expected files cover the brief only. They leave out the closing sentences and the "What the full
version does" section, since those are fixed text or free text.

| Folder | CONFIG to set | What it tests |
|---|---|---|
| `01_notes_only` | `who_we_are`: Hyperscayle, account exec. `purpose`: Pricing follow up. `as_of_date`: 2026-11-24 | Pasted notes only. People sorted A to Z. A promise and a question with no follow up shown as open. Empty stage, amount, close and owner marked as missing. No "Quiet for" line at 7 days |
| `02_csv_conflicts` | `platform`: hubspot. `as_of_date`: 2026-11-24. `purpose` and `who_we_are` blank | Two CSV rows for one account. Two close dates shown as a conflict, neither picked. `48k` shown as written with `Could not read`. No people named. No `Our side` line |

Expected output counts days from `as_of_date`, so set it to 2026-11-24 for both.
