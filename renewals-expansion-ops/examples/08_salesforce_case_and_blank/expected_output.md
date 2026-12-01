# Renewal and Expansion Plan: Not stated

**Prepared:** 2026-11-24
**Based on:** CSV with 5 rows

## Your renewal and expansion plan
```yaml
renewal_expansion_plan:
  company: ""
  renewal_owner: ""
  renewal_start_rule: ""
  expansion_definition: ""
  handoff_process: ""
  renewal_terms: ""
  review_cadence: ""
  deal_types_seen: ["New Customer", "Renewal", "Upgrade"]
```

## Where each value came from
| Value | Source |
|---|---|
| deal_types_seen | CSV |

## Not in the material
- company
- renewal_owner
- renewal_start_rule
- expansion_definition
- handoff_process
- renewal_terms
- review_cadence
- type blank in row 5. Skipped.

## Does not match
- deal_types_seen: "Renewal" (row 2) and "renewal" (row 4) differ only in case, so they are merged and written as "Renewal"
