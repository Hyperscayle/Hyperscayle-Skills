# Warehouse Data Architecture Notes: Brightwell Software

**Prepared:** 2026-11-24
**Based on:** pasted notes and CSV with 5 rows

## Your warehouse data architecture notes
```yaml
warehouse_data_architecture:
  company: "Brightwell Software"
  summary: ""
  warehouse: "BigQuery holds all go-to-market data"
  sources: ""
  loading: "A scheduled job loads the CRM into the warehouse"
  modeling: "Deal and pipeline tables are built with SQL views"
  sync_back: ""
  access: ""
  ownership: ""
  open_items: ""
  objects_named: ["Companies", "Contacts", "Deals"]
  objects_seen: ["Companies", "Contacts", "Deals", "Tickets"]
```

## Where each value came from
| Value | Source |
|---|---|
| company | notes |
| warehouse | notes |
| loading | notes |
| modeling | notes |
| objects_named | notes |
| objects_seen | CSV |

## Not in the material
- summary
- sources
- sync_back
- access
- ownership
- open_items

## Does not match
- objects_named: "Tickets" appears in the export and no note names it.
