# Outbound and Inbound Ops Notes: Not stated

**Prepared:** 2026-11-24
**Based on:** CSV with 6 rows

## Your outbound and inbound ops notes
```yaml
outbound_inbound_ops:
  company: ""
  summary: ""
  outbound_process: ""
  inbound_process: ""
  channels: ""
  prospect_lists: ""
  sequences: ""
  lead_response: ""
  handoff_to_sales: ""
  open_items: ""
  lead_statuses_named: []
  lead_statuses_seen: ["Engaged", "New"]
```

## Where each value came from
| Value | Source |
|---|---|
| lead_statuses_seen | CSV |

## Not in the material
- company
- summary
- outbound_process
- inbound_process
- channels
- prospect_lists
- sequences
- lead_response
- handoff_to_sales
- open_items
- lead_statuses_named
- Lead Status blank in row 4. Skipped.
- Lead Status blank in row 7. Skipped.

## Does not match
- lead_statuses_seen: "new" in row 3 differs from "New" only in case. Merged and written as "New".
- lead_statuses_seen: "engaged" in row 6 differs from "Engaged" only in case. Merged and written as "Engaged".
