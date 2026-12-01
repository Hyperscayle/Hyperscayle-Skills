# GTM Context: Northwind Logistics

**Prepared:** 2026-11-24
**Based on:** pasted notes

## Your context block
```yaml
# max: "" means no upper limit
gtm_context:
  company: "Northwind Logistics"
  stages: []
  stages_seen_unordered: []
  stale_after_days: ""
  size_bands:
    - { name: "Small", min: 1, max: 100 }
    - { name: "Mid", min: 50, max: 500 }
    - { name: "Large", min: 501, max: "" }
  lead_sources: ["Partner", "referral", "web"]
  owners: ["Lee Park", "Sam Cole"]
  definitions:
    lead: ""
    mql: ""
    sql: ""
    opportunity: ""
    client: ""
  fiscal_year_start: ""
```

## Where each value came from
| Value | Source |
|---|---|
| company | notes |
| size_bands | notes |
| lead_sources | notes |
| owners | notes |

## Not in the material
- definitions.lead
- definitions.mql
- definitions.sql
- definitions.opportunity
- definitions.client
- fiscal_year_start

## Does not match
- stages: the old CRM list is Prospect, Evaluate, Commit, Won, Lost. The new CRM list is Prospect, Evaluate, Verbal, Won, Lost. Left blank.
- stale_after_days: ops note one says 14 and ops note two says 30. Left blank.
- size_bands: Small (1 to 100) and Mid (50 to 500) overlap from 50 to 100. Kept as stated.
- lead_sources: "web" and "Web" differ only in case. Written as "web" (first seen).
- owners: "Lee Park" and "lee park" differ only in case. Written as "Lee Park" (first seen).
