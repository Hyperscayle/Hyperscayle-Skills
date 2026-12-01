# Pricing Ops Notes: Not stated

**Prepared:** 2026-11-24
**Based on:** CSV with 6 rows

## Your pricing ops notes
```yaml
pricing_ops:
  company: ""
  summary: ""
  pricing_model: ""
  packaging: ""
  quoting_process: ""
  discount_policy: ""
  approvals: ""
  price_changes: ""
  renewal_pricing: ""
  open_items: ""
  approval_statuses_named: []
  approval_statuses_seen: ["Approved", "Pending Approval"]
```

## Where each value came from
| Value | Source |
|---|---|
| approval_statuses_seen | CSV |

## Not in the material
- company
- summary
- pricing_model
- packaging
- quoting_process
- discount_policy
- approvals
- price_changes
- renewal_pricing
- open_items
- approval_statuses_named
- Approval Status blank in row 4. Skipped.
- Approval Status blank in row 7. Skipped.

## Does not match
- approval_statuses_seen: "approved" in row 3 differs from "Approved" only in case. Merged and written as "Approved".
- approval_statuses_seen: "pending approval" in row 6 differs from "Pending Approval" only in case. Merged and written as "Pending Approval".
