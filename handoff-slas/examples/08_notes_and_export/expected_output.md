# Handoff SLAs: Redwood Health

**Prepared:** 2026-11-24
**Based on:** pasted notes and CSV with 5 rows

## Your handoff record
```yaml
handoff_sla_design:
  company: "Redwood Health"
  status_field: "Lead Status"
  handoffs:
    - name: "Marketing to SDR"
      from: "Marketing"
      to: "SDR team"
      trigger: "a contact reaches MQL"
      sla: "within 1 business day"
    - name: "SDR to AE"
      from: "SDR team"
      to: "Account Executives"
      trigger: "an SDR books a qualified meeting"
      sla: ""
  statuses_seen: ["Accepted", "New", "Recycled", "Rejected"]
  acceptance: "the receiver sets Lead Status to Accepted"
  rejection: "a rejected handoff goes back to the sender"
  escalation: ""
```

## Where each value came from
| Value | Source |
|---|---|
| company | notes |
| status_field | CSV and notes |
| handoffs | notes |
| statuses_seen | CSV |
| acceptance | notes |
| rejection | notes |

## Not in the material
- escalation
- handoffs.SDR to AE.sla

## Does not match
- statuses_seen: "Recycled" is in the export and no note mentions this status. Kept in statuses_seen.
