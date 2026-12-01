# Lifecycle Design: Acme Cloud Services

**Prepared:** 2026-11-24
**Based on:** pasted notes

## Your lifecycle record
```yaml
lifecycle_design:
  company: "Acme Cloud Services"
  stage_field: "Lifecycle Stage"
  stages:
    - name: "Subscriber"
      definition: "Someone who signed up for the newsletter"
      entry: ""
      exit: ""
      owned_by: "Marketing"
    - name: "Lead"
      definition: "A person who has given us their details on a form"
      entry: "Form submission"
      exit: ""
      owned_by: "Marketing"
    - name: "MQL"
      definition: ""
      entry: "The lead reaches 50 points"
      exit: "Sales accepts or rejects it within 2 days"
      owned_by: "Marketing"
    - name: "SQL"
      definition: "A lead Sales has accepted"
      entry: "Sales accepts the MQL"
      exit: "A deal is created"
      owned_by: "Sales"
    - name: "Opportunity"
      definition: ""
      entry: "A deal is created"
      exit: "The deal is closed won or lost"
      owned_by: "Sales"
    - name: "Client"
      definition: "An account with a signed contract"
      entry: "A deal is closed won"
      exit: ""
      owned_by: "Client Success"
  stages_seen_unordered: []
  backward_moves: "Records do not move backward except by a RevOps request"
  recycle_path: ""
  disqualified_handling: "Disqualified records stay in Lead with a disqualified flag"
```

## Where each value came from
| Value | Source |
|---|---|
| company | notes |
| stage_field | notes |
| stages | notes |
| backward_moves | notes |
| disqualified_handling | notes |

## Not in the material
- recycle_path
- stages.Subscriber.entry
- stages.Subscriber.exit
- stages.Lead.exit
- stages.MQL.definition
- stages.Opportunity.definition
- stages.Client.exit

## Does not match
None.
