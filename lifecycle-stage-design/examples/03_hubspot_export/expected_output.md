# Lifecycle Design: Not stated

**Prepared:** 2026-11-24
**Based on:** CSV with 8 rows

## Your lifecycle record
```yaml
lifecycle_design:
  company: ""
  stage_field: "Lifecycle Stage"
  stages: []
  stages_seen_unordered: ["Customer", "lead", "MQL", "Opportunity", "SQL", "Subscriber"]
  backward_moves: ""
  recycle_path: ""
  disqualified_handling: ""
```

## Where each value came from
| Value | Source |
|---|---|
| stage_field | CSV |
| stages_seen_unordered | CSV |

## Not in the material
- company
- stages (no order stated)
- backward_moves
- recycle_path
- disqualified_handling
- Lifecycle Stage blank in row 7. Skipped.

## Does not match
- stages_seen_unordered: "lead" and "Lead" differ only in case. Written as "lead" (first seen).
