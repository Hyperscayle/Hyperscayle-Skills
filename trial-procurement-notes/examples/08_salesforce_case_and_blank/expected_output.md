# Trial and Procurement Notes: Not stated

**Prepared:** 2026-11-24
**Based on:** CSV with 6 rows

## Your trial and procurement notes
```yaml
trial_procurement:
  company: ""
  summary: ""
  trial_process: ""
  success_criteria: ""
  security_review: ""
  legal_review: ""
  procurement_steps: ""
  approvals: ""
  timeline: ""
  open_items: ""
  trial_statuses_named: []
  trial_statuses_seen: ["In Trial", "Security Review"]
```

## Where each value came from
| Value | Source |
|---|---|
| trial_statuses_seen | CSV |

## Not in the material
- company
- summary
- trial_process
- success_criteria
- security_review
- legal_review
- procurement_steps
- approvals
- timeline
- open_items
- trial_statuses_named
- Trial Status blank in row 4. Skipped.
- Trial Status blank in row 7. Skipped.

## Does not match
- trial_statuses_seen: "in trial" in row 3 differs from "In Trial" only in case. Merged and written as "In Trial".
- trial_statuses_seen: "security review" in row 6 differs from "Security Review" only in case. Merged and written as "Security Review".
