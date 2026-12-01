# Annual and Revenue Planning: Not stated

**Prepared:** 2026-11-24
**Based on:** CSV with 7 rows

## Your annual and revenue planning
```yaml
annual_revenue_planning:
  company: ""
  planning_period: ""
  revenue_target: ""
  planning_assumptions: ""
  planning_process: ""
  plan_owners: ""
  deal_types_named: []
  deal_types_seen: ["Existing Business", "new business", "renewal"]
```

## Where each value came from
| Value | Source |
|---|---|
| deal_types_seen | CSV |

## Not in the material
- company
- planning_period
- revenue_target
- planning_assumptions
- planning_process
- plan_owners
- deal_types_named
- type blank in row 4. Skipped.
- type blank in row 7. Skipped.

## Does not match
- deal_types_seen: "New Business" in row 3 differs from "new business" only in case. Merged and written as "new business".
- deal_types_seen: "Renewal" in row 6 differs from "renewal" only in case. Merged and written as "renewal".
