# Test examples

Each folder holds a small CSV (`input.csv`) and the exact report the skill should produce
(`expected_output.md`). Run every example after you edit `SKILL.md`. If the report does not match,
the edit changed behavior.

All examples use `as_of_date: "2026-11-24"`, so 2026-Q4 and 2026-11 are open periods. Examples 01 to
04 use the default CONFIG: quarters, miss 20%, beat 20%, a streak of 3 and a team limit of 10%. The
expected files cover the report only. They leave out the closing "which periods to talk through"
sentences and the "What the full version does" section, since those are fixed text or free text.

| Folder | What it tests |
|---|---|
| `01_each_check` | Each check alone and together. Actual exactly 20% under or over forecast passing. A 3 quarter streak firing check C, and a streak broken by a missing quarter, a set aside row or an unreadable amount. A blank forecast, a zero forecast and a blank actual. A blank owner. The unreadable values `TBD`, `abc` and `Quarter three`. A duplicate owner and period pair set aside. An open 2026-Q4 row skipped. Team totals at, inside and outside 10% |
| `02_formats_and_edges` | Periods written as `Q1 2026`, `2026 q2`, `Q3-2026` and `2026-q1 `. Amounts written as `"$100,000"`, `€ 110,000`, `£ 100,000`, `£79999.99` and with spaces. A negative actual. A full date and a month period in a quarter file, both set aside. A duplicate pair inside an open period. An open row with unreadable amounts. A forecast of 0 against an unreadable actual. Actual just past 20% under forecast |
| `03_hubspot_headers` | HubSpot preset: `Owner`, `Period`, `Forecast` and `Closed won amount` columns |
| `04_salesforce_headers` | Salesforce preset: `Owner Name`, `Forecast Period`, `Forecast Amount` and `Closed Amount` columns, periods written as `Q2 2026`, a blank actual |
| `05_custom` | Month periods in several formats, custom column names, miss 10%, beat 25%, a streak of 2 and a team limit of 5%. Actual exactly 25% over passing, 1 over the limit flagging, exactly 10% under passing. A 2 month streak firing check C. An owner with a missing month. An open month skipped |
| `sample_data_expected_output.md` | The expected report for `../sample_data.csv` with the default CONFIG |

To run example 05, set `period_type: "month"`, `columns` to `Rep`, `Month`, `Plan`, `Booked`, and the
thresholds to 10, 25, 2 and 5.
