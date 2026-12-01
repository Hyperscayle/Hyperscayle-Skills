# GTM Context: Not stated

**Prepared:** 2026-11-24
**Based on:** CSV with 8 rows

## Your context block
```yaml
# max: "" means no upper limit
gtm_context:
  company: ""
  stages: []
  stages_seen_unordered: ["Closed Lost", "Closed Won", "Discovery", "Proposal", "Qualify"]
  stale_after_days: ""
  size_bands: []
  lead_sources: ["Event", "Outbound", "Referral", "Website"]
  owners: ["Dana Ortiz", "Marcus Bell", "Priya Nair"]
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
| stages_seen_unordered | CSV |
| lead_sources | CSV |
| owners | CSV |

## Not in the material
- company
- stages (no order stated)
- stale_after_days
- size_bands
- definitions.lead
- definitions.mql
- definitions.sql
- definitions.opportunity
- definitions.client
- fiscal_year_start
- Original Source blank in row 6. Skipped.
- Deal Stage blank in row 7. Skipped.
- Deal owner blank in row 8. Skipped.

## Does not match
- stages_seen_unordered: "Qualify" and "qualify" differ only in case. Written as "Qualify" (first seen).
