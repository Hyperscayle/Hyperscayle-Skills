# CRM Migration Plan: Brightwater Analytics

**Prepared:** 2026-11-24
**Based on:** pasted notes and CSV with 4 rows

## Your migration record
```yaml
crm_migration_plan:
  company: "Brightwater Analytics"
  systems:
    source: "Salesforce"
    target: "HubSpot"
  objects:
    - name: "Accounts"
      mapping: "Companies"
      owner: "Ines"
  record_types_seen: ["Business Account", "Partner Account", "Person Account"]
  cutover_date: "2027-02-22"
  validation: ""
  rollback: ""
```

## Where each value came from
| Value | Source |
|---|---|
| company | notes |
| systems | notes |
| objects | notes |
| record_types_seen | CSV and notes |
| cutover_date | notes |

## Not in the material
- validation
- rollback

## Does not match
- record_types_seen: "Partner Account" is in the export and no note mentions this record type. Kept in record_types_seen.
