# ICP Builder: Not stated

**Prepared:** 2026-11-24
**Based on:** CSV with 6 rows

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
  industries_seen: ["Biotechnology", "Medical Devices"]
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
- industry blank in row 4. Skipped.
- industry blank in row 7. Skipped.

## Does not match
- industries_seen: "biotechnology" in row 3 differs from "Biotechnology" only in case. Merged and written as "Biotechnology".
- industries_seen: "Medical devices" in row 6 differs from "Medical Devices" only in case. Merged and written as "Medical Devices".
