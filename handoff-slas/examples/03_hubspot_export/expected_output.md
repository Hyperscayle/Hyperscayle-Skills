# Handoff SLAs: Not stated

**Prepared:** 2026-11-24
**Based on:** CSV with 7 rows

## Your handoff record
```yaml
handoff_sla_design:
  company: ""
  status_field: "Lead Status"
  handoffs: []
  statuses_seen: ["Attempted to contact", "New", "Open", "Qualified"]
  acceptance: ""
  rejection: ""
  escalation: ""
```

## Where each value came from
| Value | Source |
|---|---|
| status_field | CSV |
| statuses_seen | CSV |

## Not in the material
- company
- handoffs
- acceptance
- rejection
- escalation
- Lead Status blank in row 5. Skipped.

## Does not match
- statuses_seen: "new" in row 4 matches "New" apart from case. Listed once as "New".
