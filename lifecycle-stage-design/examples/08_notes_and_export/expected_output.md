# Lifecycle Design: Bluebird Print

**Prepared:** 2026-11-24
**Based on:** pasted notes and CSV with 5 rows

## Your lifecycle record
```yaml
lifecycle_design:
  company: "Bluebird Print"
  stage_field: "Lifecycle Stage"
  stages:
    - name: "Lead"
      definition: "A person we have not spoken to"
      entry: "Form submission"
      exit: "A rep books a call"
      owned_by: "Marketing"
    - name: "Qualified"
      definition: "A lead with a booked call"
      entry: "A rep books a call"
      exit: ""
      owned_by: "Sales"
    - name: "Client"
      definition: "An account with a paid invoice"
      entry: "The first invoice is paid"
      exit: ""
      owned_by: "Client Success"
  stages_seen_unordered: []
  backward_moves: ""
  recycle_path: ""
  disqualified_handling: ""
```

## Where each value came from
| Value | Source |
|---|---|
| company | notes |
| stage_field | CSV |
| stages | notes |

## Not in the material
- backward_moves
- recycle_path
- disqualified_handling
- stages.Qualified.exit
- stages.Client.exit

## Does not match
- stages: "Evangelist" appears in the export but not in the notes list. The notes list is kept.
