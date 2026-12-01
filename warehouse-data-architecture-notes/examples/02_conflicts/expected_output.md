# Warehouse Data Architecture Notes: Larkspur Health

**Prepared:** 2026-11-24
**Based on:** two pasted documents

## Your warehouse data architecture notes
```yaml
warehouse_data_architecture:
  company: "Larkspur Health"
  summary: ""
  warehouse: ""
  sources: "Data comes from the CRM and the support desk"
  loading: ""
  modeling: ""
  sync_back: ""
  access: ""
  ownership: "The data team owns the warehouse"
  open_items: ""
  objects_named: []
  objects_seen: []
```

## Where each value came from
| Value | Source |
|---|---|
| company | notes |
| sources | notes |
| ownership | notes |

## Not in the material
- summary
- loading
- modeling
- sync_back
- access
- open_items
- objects_seen

## Does not match
- warehouse: Document A says "Snowflake holds our go-to-market data". Document B says "BigQuery holds our go-to-market data".
- objects_named: Document A says "Companies, Contacts". Document B says "Companies, Contacts, Deals".
