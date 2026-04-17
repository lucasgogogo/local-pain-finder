# TASK-cycle-05-feed-downstream

> **Template note:** Cycle Task 5 of 5. Copy to `plans/active/TASK-005-feed-downstream.md` and replace placeholders. The cycle's only outbound write to {{DOWNSTREAM_CONSUMER}}.

## Metadata
- status: `draft`
- owner: agent + human
- parent_milestone: milestones/Mx-{{TARGET_AREA}}-{{CYCLE_PERIOD}}-sweep.md
- created_at: {{TODAY}}
- last_updated_at: {{TODAY}}
- priority: P1
- depends_on:
  - TASK-004-write-first-res

## Goal

Append the Top-N pain candidates from the cycle's RES report to {{DOWNSTREAM_CONSUMER}} as new candidates. Every appended item carries: pain name, theme, total score, signal grade, MVP shape (hypothesis), cold-start strategy (hypothesis), risks, and a back-link to the RES report.

## Non-goals
- No modifications to existing entries in {{DOWNSTREAM_CONSUMER}} (append-only — GOLDEN_PRINCIPLES #5)
- No modifications to any other project file on the user's machine
- No removal or reordering of existing {{DOWNSTREAM_CONSUMER}} content
- No product-building decisions — that's {{OWNER_NAME}}'s call downstream

## Context

This is the only point in the cycle where this project writes outside its own directory. The constraint is strict: **append-only**. Every appended item must be a new section; existing content stays untouched.

If {{OWNER_NAME}} later decides a candidate is worth building, that decision happens downstream (in {{DOWNSTREAM_CONSUMER}}'s own workflow), not here.

If a candidate already exists in {{DOWNSTREAM_CONSUMER}} from a prior cycle (carry-over pain, repeated signal), do NOT modify the existing entry. Add a new dated entry referencing the new RES so the trend is visible.

## Inputs
- `docs/research/RES-NNNN-{{TARGET_AREA}}-{{CYCLE_PERIOD}}.md` — Top-N section
- {{DOWNSTREAM_CONSUMER}} — current state (read first to confirm structure + check carry-overs)

## Outputs

Appended sections in {{DOWNSTREAM_CONSUMER}}, one per Top-N pain:

```markdown
## <Pain name> [from RES-NNNN, {{CYCLE_PERIOD}}]

- **Theme:** <theme>
- **Total score:** <score> / 10
- **Signal grade:** strong / medium / weak
- **MVP shape `[hypothesis, unverified]`:** <one paragraph>
- **Cold-start strategy `[hypothesis, unverified]`:** <one paragraph>
- **Key risks:** <2-3 bullets>
- **Source RES:** docs/research/RES-NNNN-{{TARGET_AREA}}-{{CYCLE_PERIOD}}.md
- **Date appended:** {{TODAY}}
```

## Invariants

- **Append-only** — no edits or deletions to existing {{DOWNSTREAM_CONSUMER}} content
- **No write outside {{DOWNSTREAM_CONSUMER}} and this project's own directory** — GOLDEN_PRINCIPLES #5
- **Every appended item back-links to the RES** so the evidence chain is preserved
- **Hypothesis tags preserved** — MVP shape and cold-start tagged `[hypothesis, unverified]`
- **Date stamp present** so future cross-cycle review can spot trends
- **Carry-over pains add new entry, don't overwrite** — preserves trend history

## Planned File Changes

Modified (append-only):
- {{DOWNSTREAM_CONSUMER}}

## Eval / Test Commands

```bash
# Confirm appended entries reference the right RES
grep -c "RES-.*-{{CYCLE_PERIOD}}" {{DOWNSTREAM_CONSUMER}}

# Confirm hypothesis tags are preserved
grep -c "\[hypothesis, unverified\]" {{DOWNSTREAM_CONSUMER}}
```

## Acceptance

- Top-N pains from RES all appended to {{DOWNSTREAM_CONSUMER}}
- Each appended entry has all required fields (theme / score / signal / MVP / cold-start / risks / source RES / date)
- No existing {{DOWNSTREAM_CONSUMER}} content was modified or deleted (diff-check before commit)
- {{OWNER_NAME}} confirms the new entries land cleanly in {{DOWNSTREAM_CONSUMER}}'s expected structure

## Progress Log
- {{TODAY}} draft created

## Blockers
- blocker_type: none
- description: none
- impact: none
- next_action: wait for TASK-004 to complete

## Decisions Made In-Task
(Filled during execution.)

## Eval Results
(Filled at close-out.)

## Evidence / Artifacts
(Filled at close-out — diff link or appended-section line numbers.)

## Follow-up Tasks
- (Cycle close — Milestone enters `completed` after this Task is merged. Next cycle opens a new Milestone.)

## Completion Summary
(Filled at close-out.)
