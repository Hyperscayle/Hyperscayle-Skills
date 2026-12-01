# Client Success Ops Notes: Not stated

**Prepared:** 2026-11-24
**Based on:** CSV with 6 rows

## Your client success ops notes
```yaml
client_success_ops:
  company: ""
  summary: ""
  onboarding_handoff: ""
  health_tracking: ""
  renewal_process: ""
  expansion_process: ""
  escalation_path: ""
  review_cadence: ""
  churn_reasons: ""
  open_items: ""
  health_levels_named: []
  health_levels_seen: ["At Risk", "Healthy"]
```

## Where each value came from
| Value | Source |
|---|---|
| health_levels_seen | CSV |

## Not in the material
- company
- summary
- onboarding_handoff
- health_tracking
- renewal_process
- expansion_process
- escalation_path
- review_cadence
- churn_reasons
- open_items
- health_levels_named
- health status blank in row 4. Skipped.
- health status blank in row 7. Skipped.

## Does not match
- health_levels_seen: "healthy" in row 3 differs from "Healthy" only in case. Merged and written as "Healthy".
- health_levels_seen: "at risk" in row 6 differs from "At Risk" only in case. Merged and written as "At Risk".
