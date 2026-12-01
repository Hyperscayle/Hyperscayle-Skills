# CRM Migration Plan: Not stated

**Prepared:** 2026-11-24
**Based on:** CSV with 5 rows

## Your migration record
```yaml
crm_migration_plan:
  company: ""
  systems:
    source: ""
    target: ""
  objects: []
  record_types_seen: ["Customer", "Partner", "Prospect"]
  cutover_date: ""
  validation: ""
  rollback: ""
```

## Where each value came from
| Value | Source |
|---|---|
| record_types_seen | CSV |

## Not in the material
- company
- systems
- objects
- cutover_date
- validation
- rollback

## Does not match
- record_types_seen: "prospect" in row 5 matches "Prospect" apart from case. Listed once as "Prospect".
