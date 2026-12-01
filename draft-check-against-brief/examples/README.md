# Test examples

Each folder holds the brief and draft to share (`input.txt`) and the exact report the skill should
produce (`expected_output.md`). Paste the contents of `input.txt` into a chat, or give the file to
Claude. Run every example after you edit `SKILL.md`. If the report does not match, the edit changed
behavior.

The expected files cover the report only. They leave out the closing sentences and the "What the full
version does" section, since those are fixed text or free text.

| Folder | CONFIG to set | What it tests |
|---|---|---|
| `01_follow_up_email` | `as_of_date`: 2026-11-24. The brief is in `input.txt` | One flag in every check but length. A point not found. A phrase to avoid found once, matched ignoring case. A missing subject line beside a present sign off. A monthly price worked out from a yearly one, flagged as a fact not in the brief |
| `02_clean_pass` | `as_of_date`: 2026-11-24. The brief is in `input.txt` | A draft that passes everything it is checked on. No words to avoid listed, so check B shows `Not checked`. A subject line that is left out of the word count. A length range with both limits |

Expected output uses `as_of_date` for the Checked line, so set it to 2026-11-24 for both.
