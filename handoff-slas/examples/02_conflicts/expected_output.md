# Handoff SLAs: Bluepeak Analytics

**Prepared:** 2026-11-24
**Based on:** pasted notes

## Your handoff record
```yaml
handoff_sla_design:
  company: "Bluepeak Analytics"
  status_field: "Lead Status"
  handoffs:
    - name: "Marketing to SDR"
      from: "Marketing"
      to: "SDR team"
      trigger: "a lead is marked MQL"
      sla: ""
    - name: "SDR to AE"
      from: "SDR team"
      to: "Account Executives"
      trigger: "an SDR books a meeting"
      sla: "within 4 business hours"
  statuses_seen: []
  acceptance: "the receiver sets Lead Status to Accepted"
  rejection: "the receiver sends it back to the sender"
  escalation: ""
```

## Where each value came from
| Value | Source |
|---|---|
| company | notes |
| status_field | notes |
| handoffs | notes |
| acceptance | notes |
| rejection | notes |

## Not in the material
- statuses_seen

## Does not match
- handoffs.Marketing to SDR.sla: the sales handbook says "within 1 business day". The ops wiki says "within 2 business days". Left blank.
- escalation: the sales handbook says "a missed time limit goes to the sales manager". The ops wiki says "a missed time limit goes to the RevOps lead". Left blank.
