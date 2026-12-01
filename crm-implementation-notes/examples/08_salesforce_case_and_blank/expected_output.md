# HubSpot and Salesforce Implementation Notes: Not stated

**Prepared:** 2026-11-24
**Based on:** CSV with 6 rows

## Your CRM implementation notes
```yaml
crm_implementation_notes:
  company: ""
  summary: ""
  platform_in_use: ""
  objects_used: ""
  custom_properties: ""
  integrations: ""
  automations: ""
  user_access: ""
  data_migration: ""
  open_items: ""
  stages_named: []
  stages_seen: ["Closed Won", "Prospecting"]
```

## Where each value came from
| Value | Source |
|---|---|
| stages_seen | CSV |

## Not in the material
- company
- summary
- platform_in_use
- objects_used
- custom_properties
- integrations
- automations
- user_access
- data_migration
- open_items
- stages_named
- stage blank in row 4. Skipped.
- stage blank in row 7. Skipped.

## Does not match
- stages_seen: "prospecting" in row 3 differs from "Prospecting" only in case. Merged and written as "Prospecting".
- stages_seen: "closed won" in row 6 differs from "Closed Won" only in case. Merged and written as "Closed Won".
