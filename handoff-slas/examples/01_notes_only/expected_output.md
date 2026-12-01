# Handoff SLAs: Northwind Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

## Your handoff record
```yaml
handoff_sla_design:
  company: "Northwind Software"
  status_field: "Lead Status"
  handoffs:
    - name: "Marketing to SDR"
      from: "Marketing"
      to: "SDR team"
      trigger: "a lead reaches the MQL score"
      sla: "within 1 business day"
    - name: "SDR to AE"
      from: "SDR team"
      to: "Account Executives"
      trigger: "an SDR books a qualified meeting"
      sla: "within 4 business hours"
    - name: "AE to Client Success"
      from: "Account Executives"
      to: "Client Success"
      trigger: "a deal is marked closed won"
      sla: ""
  statuses_seen: []
  acceptance: "the receiver sets Lead Status to Accepted"
  rejection: "the receiver sends it back to the sender with a reason"
  escalation: "a missed time limit goes to the RevOps lead"
```

## Where each value came from
| Value | Source |
|---|---|
| company | notes |
| status_field | notes |
| handoffs | notes |
| acceptance | notes |
| rejection | notes |
| escalation | notes |

## Not in the material
- statuses_seen
- handoffs.AE to Client Success.sla

## Does not match
None.
