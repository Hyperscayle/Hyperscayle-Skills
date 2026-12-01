# Routing Design: Northwind Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

## Your routing record
```yaml
routing_design:
  company: "Northwind Software"
  owner_field: "Lead Owner"
  rules:
    - name: "Named accounts"
      condition: "the lead's company is on the named account list"
      assign_to: "the account's assigned rep"
      method: ""
    - name: "Enterprise"
      condition: "the company has 1,000 or more employees"
      assign_to: "Enterprise team"
      method: "round robin"
    - name: "Mid-market"
      condition: "the company has 100 to 999 employees"
      assign_to: "Mid-market team"
      method: "round robin"
    - name: "Small business"
      condition: "the company has fewer than 100 employees"
      assign_to: "Inbound team"
      method: "round robin"
  owners_seen: []
  default_owner: "Leads that match no rule go to Dana Cole"
  reassignment: "A lead not worked within 2 business days is reassigned to the next rep in the team"
  unassigned_handling: "Leads with no owner sit in the Unassigned queue until the ops lead clears it on Fridays"
```

## Where each value came from
| Value | Source |
|---|---|
| company | notes |
| owner_field | notes |
| rules | notes |
| default_owner | notes |
| reassignment | notes |
| unassigned_handling | notes |

## Not in the material
- owners_seen
- rules.Named accounts.method

## Does not match
None.
