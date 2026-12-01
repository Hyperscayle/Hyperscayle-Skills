# Deal Desk Basics: Not stated

**Prepared:** 2026-11-24
**Based on:** CSV with 5 rows

## Your deal desk basics
```yaml
deal_desk_basics:
  company: ""
  deal_desk_owner: ""
  request_triggers: ""
  approval_levels: ""
  discount_rule: ""
  nonstandard_terms_rule: ""
  turnaround_expectation: ""
  approval_statuses_seen: ["Approved", "Pending", "Rejected"]
```

## Where each value came from
| Value | Source |
|---|---|
| approval_statuses_seen | CSV |

## Not in the material
- company
- deal_desk_owner
- request_triggers
- approval_levels
- discount_rule
- nonstandard_terms_rule
- turnaround_expectation
- approval status blank in row 5. Skipped.

## Does not match
- approval_statuses_seen: "Approved" (row 2) and "approved" (row 4) differ only in case, so they are merged and written as "Approved"
