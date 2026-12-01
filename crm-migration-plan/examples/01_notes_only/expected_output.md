# CRM Migration Plan: Northwind Software

**Prepared:** 2026-11-24
**Based on:** pasted notes

## Your migration record
```yaml
crm_migration_plan:
  company: "Northwind Software"
  systems:
    source: "HubSpot"
    target: "Salesforce"
  objects:
    - name: "Contacts"
      mapping: "Contacts in Salesforce"
      owner: "Priya"
    - name: "Companies"
      mapping: "Accounts"
      owner: "Marcus"
    - name: "Deals"
      mapping: "Opportunities"
      owner: ""
  record_types_seen: []
  cutover_date: "2027-01-18"
  validation: "record counts must match for each object, and the team reads 50 sampled records by hand"
  rollback: ""
```

## Where each value came from
| Value | Source |
|---|---|
| company | notes |
| systems | notes |
| objects | notes |
| cutover_date | notes |
| validation | notes |

## Not in the material
- record_types_seen
- rollback
- objects.Deals.owner

## Does not match
None.
