# Tech Stack and Data Governance: Not stated

**Prepared:** 2026-11-24
**Based on:** CSV with 7 rows

## Your tech stack and data governance
```yaml
tech_stack_data_governance:
  company: ""
  systems_in_use: ""
  system_owners: ""
  data_standards: ""
  data_owners: ""
  change_approval: ""
  deal_types_named: []
  deal_types_seen: ["new business", "renewal", "Upsell"]
```

## Where each value came from
| Value | Source |
|---|---|
| deal_types_seen | CSV |

## Not in the material
- company
- systems_in_use
- system_owners
- data_standards
- data_owners
- change_approval
- deal_types_named
- type blank in row 4. Skipped.
- type blank in row 7. Skipped.

## Does not match
- deal_types_seen: "New Business" in row 3 differs from "new business" only in case. Merged and written as "new business".
- deal_types_seen: "Renewal" in row 6 differs from "renewal" only in case. Merged and written as "renewal".
