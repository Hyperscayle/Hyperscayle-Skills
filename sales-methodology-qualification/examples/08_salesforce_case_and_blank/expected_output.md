# Sales Methodology and Qualification Gates: Not stated

**Prepared:** 2026-11-24
**Based on:** CSV with 7 rows

## Your sales methodology and qualification gates
```yaml
sales_methodology_qualification:
  company: ""
  methodology: ""
  qualification_criteria: ""
  stage_exit_gates: ""
  handoff_rules: ""
  disqualification_rules: ""
  stages_named: []
  stages_seen: ["Closed Won", "proposal", "qualification"]
```

## Where each value came from
| Value | Source |
|---|---|
| stages_seen | CSV |

## Not in the material
- company
- methodology
- qualification_criteria
- stage_exit_gates
- handoff_rules
- disqualification_rules
- stages_named
- stage blank in row 4. Skipped.
- stage blank in row 7. Skipped.

## Does not match
- stages_seen: "Qualification" in row 3 differs from "qualification" only in case. Merged and written as "qualification".
- stages_seen: "Proposal" in row 6 differs from "proposal" only in case. Merged and written as "proposal".
