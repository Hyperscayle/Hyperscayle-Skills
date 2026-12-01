# Routing Design: Redwood Health

**Prepared:** 2026-11-24
**Based on:** pasted notes and CSV with 5 rows

## Your routing record
```yaml
routing_design:
  company: "Redwood Health"
  owner_field: "Contact Owner"
  rules:
    - name: "Existing accounts"
      condition: "the contact's company has a closed won deal"
      assign_to: "the account owner"
      method: ""
    - name: "New business"
      condition: "all other contacts"
      assign_to: "Sales team"
      method: "round robin"
  owners_seen: ["Jordan Ellis", "Mia Torres", "Noor Rahman", "Sam Okafor"]
  default_owner: "Leads that match no rule go to Noor Rahman"
  reassignment: ""
  unassigned_handling: ""
```

## Where each value came from
| Value | Source |
|---|---|
| company | notes |
| owner_field | CSV and notes |
| rules | notes |
| owners_seen | CSV |
| default_owner | notes |

## Not in the material
- reassignment
- unassigned_handling
- rules.Existing accounts.method

## Does not match
- owners_seen: "Sam Okafor" is in the export and no note mentions this owner. Kept in owners_seen.
