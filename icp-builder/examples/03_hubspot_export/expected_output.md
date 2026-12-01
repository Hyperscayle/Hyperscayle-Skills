# ICP Builder: Not stated

**Prepared:** 2026-11-24
**Based on:** CSV with 5 rows

## Your ideal client profile
```yaml
icp_builder:
  company: ""
  target_industries: ""
  company_size: ""
  target_regions: ""
  buyer_roles: ""
  buying_triggers: ""
  exclusions: ""
  industries_seen: ["Logistics", "Manufacturing", "Retail"]
```

## Where each value came from
| Value | Source |
|---|---|
| industries_seen | CSV |

## Not in the material
- company
- target_industries
- company_size
- target_regions
- buyer_roles
- buying_triggers
- exclusions

## Does not match
- industries_seen: "retail" in row 5 differs from "Retail" only in case. Merged and written as "Retail".
