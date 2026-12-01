# AI in GTM and Call Insights Notes: Not stated

**Prepared:** 2026-11-24
**Based on:** CSV with 6 rows

## Your AI in GTM and call insights notes
```yaml
ai_gtm_call_insights:
  company: ""
  summary: ""
  ai_use_cases: ""
  call_recording: ""
  call_insights: ""
  data_used: ""
  human_review: ""
  guardrails: ""
  ownership: ""
  open_items: ""
  call_outcomes_named: []
  call_outcomes_seen: ["Connected", "No answer"]
```

## Where each value came from
| Value | Source |
|---|---|
| call_outcomes_seen | CSV |

## Not in the material
- company
- summary
- ai_use_cases
- call_recording
- call_insights
- data_used
- human_review
- guardrails
- ownership
- open_items
- call_outcomes_named
- Call Result blank in row 4. Skipped.
- Call Result blank in row 7. Skipped.

## Does not match
- call_outcomes_seen: "connected" in row 3 differs from "Connected" only in case. Merged and written as "Connected".
- call_outcomes_seen: "no answer" in row 6 differs from "No answer" only in case. Merged and written as "No answer".
