# CRM Migration Plan: Cobalt Freight

**Prepared:** 2026-11-24
**Based on:** pasted notes

## Your migration record
```yaml
crm_migration_plan:
  company: "Cobalt Freight"
  systems:
    source: "Salesforce"
    target: "HubSpot"
  objects:
    - name: "Accounts"
      mapping: "Companies"
      owner: "Dana"
    - name: "Leads"
      mapping: "Contacts"
      owner: "Theo"
  record_types_seen: []
  cutover_date: ""
  validation: "a sample of 100 records per object is compared field by field"
  rollback: ""
```

## Where each value came from
| Value | Source |
|---|---|
| company | notes |
| systems | notes |
| objects | notes |
| validation | notes |

## Not in the material
- record_types_seen

## Does not match
- cutover_date: Document A says "2027-02-01" and Document B says "2027-02-15". Left blank.
- rollback: Document A says "keep Salesforce read-only for 30 days after cutover" and Document B says "keep Salesforce read-only for 60 days after cutover". Left blank.
