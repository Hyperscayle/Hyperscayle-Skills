# Routing Design: Bluepeak Analytics

**Prepared:** 2026-11-24
**Based on:** pasted notes

## Your routing record
```yaml
routing_design:
  company: "Bluepeak Analytics"
  owner_field: "Lead Owner"
  rules:
    - name: "Partner referrals"
      condition: "the lead source is Partner"
      assign_to: "Partner team"
      method: "round robin"
    - name: "Enterprise"
      condition: "the company has 500 or more employees"
      assign_to: "Enterprise team"
      method: ""
    - name: "Commercial"
      condition: "the company has fewer than 500 employees"
      assign_to: "Commercial team"
      method: "round robin"
  owners_seen: []
  default_owner: ""
  reassignment: "A lead not worked within 3 business days is reassigned by the sales manager"
  unassigned_handling: ""
```

## Where each value came from
| Value | Source |
|---|---|
| company | notes |
| owner_field | notes |
| rules | notes |
| reassignment | notes |

## Not in the material
- owners_seen
- unassigned_handling

## Does not match
- rules.Enterprise.method: the sales handbook says "round robin". The ops wiki says "weighted round robin". Left blank.
- default_owner: the sales handbook says "Leads that match no rule go to Priya Shah". The ops wiki says "Leads that match no rule go to Marcus Webb". Left blank.
