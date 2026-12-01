# Routing Design: Not stated

**Prepared:** 2026-11-24
**Based on:** CSV with 7 rows

## Your routing record
```yaml
routing_design:
  company: ""
  owner_field: "Contact Owner"
  rules: []
  owners_seen: ["Jordan Ellis", "Mia Torres", "Sam Okafor"]
  default_owner: ""
  reassignment: ""
  unassigned_handling: ""
```

## Where each value came from
| Value | Source |
|---|---|
| owner_field | CSV |
| owners_seen | CSV |

## Not in the material
- company
- rules
- default_owner
- reassignment
- unassigned_handling
- Contact Owner blank in row 5. Skipped.

## Does not match
- owners_seen: "jordan ellis" in row 4 matches "Jordan Ellis" apart from case. Listed once as "Jordan Ellis".
