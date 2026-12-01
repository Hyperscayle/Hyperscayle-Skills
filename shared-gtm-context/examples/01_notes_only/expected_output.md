# GTM Context: Acme Cloud Services

**Prepared:** 2026-11-24
**Based on:** pasted notes

## Your context block
```yaml
# max: "" means no upper limit
gtm_context:
  company: "Acme Cloud Services"
  stages:
    - { name: "Qualify", type: "open" }
    - { name: "Discovery", type: "open" }
    - { name: "Proposal", type: "open" }
    - { name: "Negotiation", type: "open" }
    - { name: "Closed Won", type: "won" }
    - { name: "Closed Lost", type: "lost" }
  stages_seen_unordered: []
  stale_after_days: 21
  size_bands:
    - { name: "Small", min: 1, max: 49 }
    - { name: "Mid", min: 50, max: 249 }
    - { name: "Enterprise", min: 250, max: "" }
  lead_sources: ["Event", "Outbound", "Referral", "Website"]
  owners: ["Dana Ortiz", "Marcus Bell", "Priya Nair"]
  definitions:
    lead: ""
    mql: "a lead that scores 60 or more and has opened an email in the last 30 days"
    sql: ""
    opportunity: ""
    client: ""
  fiscal_year_start: "February"
```

## Where each value came from
| Value | Source |
|---|---|
| company | notes |
| stages | notes |
| stale_after_days | notes |
| size_bands | notes |
| lead_sources | notes |
| owners | notes |
| definitions.mql | notes |
| fiscal_year_start | notes |

## Not in the material
- definitions.lead
- definitions.sql
- definitions.opportunity
- definitions.client

## Does not match
None.
