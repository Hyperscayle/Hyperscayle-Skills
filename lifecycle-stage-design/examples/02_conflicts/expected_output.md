# Lifecycle Design: Northwind Logistics

**Prepared:** 2026-11-24
**Based on:** pasted notes

## Your lifecycle record
```yaml
lifecycle_design:
  company: "Northwind Logistics"
  stage_field: ""
  stages:
    - name: "Lead"
      definition: ""
      entry: "Form submission or list upload"
      exit: "It becomes an MQL"
      owned_by: "Marketing"
    - name: "MQL"
      definition: ""
      entry: ""
      exit: "It becomes an SQL or is rejected"
      owned_by: "Marketing"
    - name: "SQL"
      definition: ""
      entry: "Sales accepts the MQL"
      exit: "A deal is created"
      owned_by: "Sales"
    - name: "Client"
      definition: ""
      entry: "A deal is closed won"
      exit: ""
      owned_by: "Sales"
  stages_seen_unordered: []
  backward_moves: "Only RevOps can move a record backward"
  recycle_path: ""
  disqualified_handling: ""
```

## Where each value came from
| Value | Source |
|---|---|
| company | notes |
| stages | notes |
| backward_moves | notes |

## Not in the material
- stage_field
- disqualified_handling
- stages.Lead.definition
- stages.MQL.entry
- stages.SQL.definition
- stages.Client.definition
- stages.Client.exit

## Does not match
- stages.MQL.definition: the sales handbook says "A lead that has booked a call". The marketing deck says "A lead that has scored 40 or more". Left blank.
- recycle_path: the sales handbook says "Rejected MQLs go back to Lead after 30 days". The marketing deck says "Rejected MQLs go to Nurture and stay there". Left blank.
