# TASK-cycle-04-write-res

> **Template note:** Cycle Task 4 of 5. Copy to `plans/active/TASK-004-write-first-res.md` and replace placeholders. RES = the cycle's main artifact.

## Metadata
- status: `draft`
- owner: agent + human
- parent_milestone: milestones/Mx-{{TARGET_AREA}}-{{CYCLE_PERIOD}}-sweep.md
- created_at: {{TODAY}}
- last_updated_at: {{TODAY}}
- priority: P1
- depends_on:
  - TASK-003-aggregate-and-score

## Goal

Write `docs/research/RES-NNNN-{{TARGET_AREA}}-{{CYCLE_PERIOD}}.md` — the cycle's main artifact. The RES synthesizes the graded pain list into a readable, defensible report: top pains, evidence, signal strength, MVP shape hypotheses, recommended downstream candidates, and process improvements for next cycle.

## Non-goals
- No downstream feed (TASK-005)
- No rescoring or re-aggregation (that's TASK-003 — if data shape changes, go back, don't fix here)
- No new data collection
- No product-building (always out of scope)

## Context

The RES is the only "output that leaves this project". Everything else (raw archives, processed files, scoring sheets) is intermediate. The RES is what {{OWNER_NAME}} reads, refers back to in 6 months, and uses to decide what to build next.

That means the RES must be:
- Self-contained (a future reader can understand without reading any raw data)
- Honest about uncertainty (signal grades, hypotheses tagged `[unverified]`)
- Reviewable (every claim links back to raw evidence)

Use `templates/docs/RES-template.md` as the starting structure. Don't deviate from the field set without good reason.

## Inputs
- `data/processed/{{CYCLE_PERIOD}}-themes.md`
- `data/processed/{{CYCLE_PERIOD}}-scored.md`
- `data/processed/{{CYCLE_PERIOD}}-graded.md`
- `templates/docs/RES-template.md`
- `docs/CHANNELS.md` (for channel inventory + status table)
- `docs/GOLDEN_PRINCIPLES.md` (especially #6 — flag any AI-memory facts as `[needs human verification]`)
- Previous cycle's RES (if any), for cross-cycle comparison section

## Outputs

```
docs/research/RES-NNNN-{{TARGET_AREA}}-{{CYCLE_PERIOD}}.md
```

Where `NNNN` is zero-padded sequential (0001 for first cycle, 0002 for next, ...).

## Invariants

- **Every Top-N pain has ≥ 1 evidence link** (URL or `data/raw/...` path) — GOLDEN_PRINCIPLES #1
- **Every score axis cited** — copied forward from `scored.md`, no changes
- **MVP shape and cold-start strategy tagged `[hypothesis, unverified]`** — they are not validated by this cycle
- **Channel inventory exact** — list the channels that ran, channels that BLOCKED, and why; do not omit
- **Anonymization confirmed** — RES section explicitly states "all raw data anonymized per GOLDEN_PRINCIPLES #2"
- **Signal disclosure section present** — RES is signal aggregation, not market validation

## Planned File Changes

New:
- `docs/research/RES-NNNN-{{TARGET_AREA}}-{{CYCLE_PERIOD}}.md`

## Eval / Test Commands

```bash
ls docs/research/RES-*-{{TARGET_AREA}}-{{CYCLE_PERIOD}}.md

# Every Top-N pain should have at least one evidence link
grep -A 30 "Top-N pains" docs/research/RES-*-{{TARGET_AREA}}-{{CYCLE_PERIOD}}.md | grep -c "https://\|data/raw/"
```

## Acceptance

- RES file exists at the right path with correct numbering
- All template sections filled (Context / Questions / Method / Findings / Recommendations / Open questions / Cross-cycle comparison / Signal disclosure / Next actions)
- Channel inventory matches `docs/CHANNELS.md` (status column accurate)
- Top-N pains: each has Theme + Description + Evidence + Score breakdown + Signal strength + MVP shape (hypothesis) + Cold-start strategy (hypothesis) + Risks
- Eliminated candidates table present (which pains failed which threshold + why)
- "Promising but unverified" section present (high score + weak signal — flagged for next cycle deeper investigation)
- {{OWNER_NAME}} reviews and approves status → `completed`

## Progress Log
- {{TODAY}} draft created

## Blockers
- blocker_type: none
- description: none
- impact: none
- next_action: wait for TASK-003 to complete

## Decisions Made In-Task
(Filled during execution.)

## Eval Results
(Filled at close-out.)

## Evidence / Artifacts
(Filled at close-out — RES file path.)

## Follow-up Tasks
- TASK-005-feed-downstream

## Completion Summary
(Filled at close-out.)
