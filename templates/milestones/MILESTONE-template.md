# Mx-<short-name>

> **Template note:** Standard Milestone shell. When opening a new Milestone, copy this file to `milestones/Mx-<short-name>.md` and replace placeholders. Field names stay in English as anchors; body in your working language.

---

## Metadata
- status: `planned` | `active` | `ready-for-downstream` | `at_risk` | `completed` | `deferred`
- owner: <human | agent | team>
- created_at: YYYY-MM-DD
- last_updated_at: YYYY-MM-DD
- target_window: <optional, e.g., {{CYCLE_PERIOD}}>
- parent_product_doc: docs/PRODUCT_SCOPE.md

## Objective
<What capability does this Milestone deliver? One paragraph.>

## Why this milestone exists now
<Why this cycle, not next? Motivation, timing, dependencies.>

## Included
- <workflow / capability 1>
- <workflow / capability 2>

## Explicitly Excluded
- <thing deliberately not done + why>
- <thing not allowed to creep in>

## Exit Gates
- [ ] <observable condition 1>
- [ ] <observable condition 2>
- [ ] <observable condition 3>

## Required Workstreams
- <workstream A>
- <workstream B>

## Key Task Links
- TASK-xxx-<short-name>
- TASK-yyy-<short-name>

## Dependencies
- <upstream Milestone / shared Task / external constraint>

## Risks
- <risk 1 + mitigation>
- <risk 2 + mitigation>

## Open Questions
- <unresolved question 1>

## Notes on shared dependencies
<If this Milestone depends on Tasks in other Milestones, link them here.>

## Completion Summary
<Filled only when entering completed or ready-for-downstream. State what was delivered, what wasn't, what became Follow-up.>

## Change Log
- YYYY-MM-DD — Created
- YYYY-MM-DD — <scope change / Exit Gate change / status change>

---

## Usage rules

1. **Milestone = capability delivery package**, not a backlog. One Milestone = one user-visible thing done.
2. **Don't list every tiny Task** in the Milestone. Only link Tasks that directly affect Exit Gates.
3. **Scope changes go in Change Log.** No silent expansion or trimming.
4. **Each Exit Gate must be verifiable** ("can tick / can't tick" form, not "do well").
5. **Concurrency rule:** at most 1 active product Milestone at a time (optionally + 1 ready-for-downstream + 1 platform/cleanup).
6. **Completion Summary written only at close-out.** No "expected delivery" pre-fills.
