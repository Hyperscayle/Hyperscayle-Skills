# Warehouse Data Architecture Notes: Fernhill Retail

**Prepared:** 2026-11-24
**Based on:** pasted notes

## Your warehouse data architecture notes
```yaml
warehouse_data_architecture:
  company: "Fernhill Retail"
  summary: "Fernhill Retail runs its go-to-market reporting from one warehouse"
  warehouse: "Snowflake holds all go-to-market data"
  sources: "Data comes from the CRM, the billing system and the product database"
  loading: "A managed connector loads the CRM every night"
  modeling: "Tables are shaped with dbt models into account and pipeline tables"
  sync_back: "Account health scores are written back to the CRM"
  access: "Analytics and RevOps can read the warehouse. Only the data team can change it"
  ownership: "The data team owns the warehouse. RevOps owns the syncs"
  open_items: "Still to do: document the billing table rules"
  objects_named: ["Companies", "Contacts", "Deals"]
  objects_seen: []
```

## Where each value came from
| Value | Source |
|---|---|
| company | notes |
| summary | notes |
| warehouse | notes |
| sources | notes |
| loading | notes |
| modeling | notes |
| sync_back | notes |
| access | notes |
| ownership | notes |
| open_items | notes |
| objects_named | notes |

## Not in the material
- objects_seen

## Does not match
None.
