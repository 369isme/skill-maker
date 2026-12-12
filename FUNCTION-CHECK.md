# Skill Workshop

## Function check

| Capability | Origin | Status | Verification |
|---|---|---|---|
| Decide skill vs one-off prompt | Existing | covered | Folder-worthiness section |
| Raw material collection | Existing | covered | Raw material list |
| Trigger description in request language | Inspiration + existing | covered | Workflow step 1 with weak/strong pair |
| Neighbor-skill separation | Inspiration + existing | covered | Workflow step 1 rules |
| Ordered steps, cheap checks first | Existing | covered | Workflow step 2 |
| Approval gates inside flow | Existing | covered | Workflow steps 2-3 |
| Never-invent boundaries | Existing | covered | Workflow step 3 |
| Language rules per surface | Existing | covered | Workflow step 3 |
| Thin center file, references for bulk | Inspiration + existing | covered | Workflow step 4 |
| Original worked and near-miss examples | Existing | covered | Workflow step 5 |
| Trigger tests both directions | Inspiration + existing | covered | Workflow step 6 |
| Eval set with rubric and scoring | Inspiration, added | covered | Workflow step 7 table |
| Pressure cases resisting rationalization | Inspiration, added | covered | Workflow step 7 closing note |
| Regression rerun after revision | Inspiration, added | covered | Workflow steps 7 and 9 |
| Real-task run before shipping | Existing | covered | Workflow step 8 |
| YAML and reference verification | Existing | covered | Workflow step 8 |
| Iterate one variable at a time | Inspiration, added | covered | Workflow step 9 |
| Failure-mode catalog | Existing | covered | Failure modes section |
| Acceptance gate checklist | Existing | covered | Acceptance gate section |
| Auto-clip worked example | Existing | covered | Worked example section |
| Automated eval harness execution | Inspiration | covered via external tool | Needs a runtime or script runner; guidance only here |
| Cross-runtime trigger guarantee | New ask | gap | Trigger behavior varies by runtime; retest per runtime |
| Publishing to catalog | Existing | gap | Deliberate: separate approval plus external catalog tooling |

## Honest summary

Design, drafting, trigger testing, and eval guidance is covered.
Running evals needs an agent runtime or script tooling, and
trigger behavior cannot be guaranteed across runtimes. Full
parity with an automated harness would be a false claim.
