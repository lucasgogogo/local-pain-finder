# TASK-cycle-03-aggregate-score

> **Template note:** Cycle Task 3 of 5. Copy to `plans/active/TASK-003-aggregate-and-score.md` and replace placeholders.

## Metadata
- status: `draft`
- owner: agent + human
- parent_milestone: milestones/Mx-{{TARGET_AREA}}-{{CYCLE_PERIOD}}-sweep.md
- created_at: {{TODAY}}
- last_updated_at: {{TODAY}}
- priority: P1
- depends_on:
  - TASK-001-online-channels-sweep
  - TASK-002-offline-channels-sweep

## Goal

Take all raw archives from TASK-001 and TASK-002, group records by theme, **apply both PRODUCT_SCOPE.md hard thresholds (AI-buildable + Product Reality ≥ 3/4) as a pre-filter**, score the survivors on 4 axes (Frequency × Impact × AI-Feasibility × Product-Reality), assign signal grades (≥ 3 channels = strong / 2 = medium / 1 high-frequency = weak / 1 single mention = unverified), and output a graded pain list.

## Non-goals
- No RES report (TASK-004)
- No downstream feed (TASK-005)
- No new data collection (if data is thin, go back to TASK-001/002 — don't fabricate here)
- **Never build any of the discovered products** (out of scope for this entire project)

## Context

This Task converts noise into signal. Raw data is scattered posts / interview snippets / search queries; this Task aggregates them into "how many independent sources are saying the same thing".

Scoring drives Top-N selection. Following GOLDEN_PRINCIPLES #3 strictly is non-negotiable — feel-based scoring collapses the entire downstream pipeline.

## Inputs
- All `data/raw/*/{{CYCLE_PERIOD}}.md` files (from TASK-001 + TASK-002)
- `docs/PRODUCT_SCOPE.md` (both hard constraints + Product Reality 4 dimensions)
- `docs/GOLDEN_PRINCIPLES.md` #3 (scoring rules)
- `docs/CHANNELS.md` section 3 (signal grading scale)

## Outputs

```
data/processed/{{CYCLE_PERIOD}}-themes.md    (theme groupings, every pain has source links)
data/processed/{{CYCLE_PERIOD}}-scored.md    (survivors + 4-axis scores)
data/processed/{{CYCLE_PERIOD}}-graded.md    (signal-graded, ranked by total score)
```

### themes.md structure

One section per theme (suggested buckets: transit, food, civic, family, pets, secondhand, local services, education, healthcare, other) — adapt to {{TARGET_AREA}}:

```markdown
## Theme: Local services

### Pain T-001: No way to find vetted local trades (cleaners, contractors, repair)
- Sources:
  - reddit_user_023, https://reddit.com/r/<area>/...
  - fb_user_007, [screenshot: data/raw/facebook/screenshots/xxx.png]
  - Friend B interview, data/raw/interviews_friends/{{CYCLE_PERIOD}}.md#friend-b
- Original quotes:
  - "..."
  - "..."
- Channel count: 3
```

End of `themes.md` MUST include a "Eliminated candidates (failed hard threshold)" section listing pains rejected and which threshold they failed.

### scored.md structure

> **Pre-filter:** `scored.md` only contains pains that pass BOTH PRODUCT_SCOPE hard thresholds:
> 1. **AI-buildable** (0/1 gate) — AI can independently build the core
> 2. **Product Reality ≥ 3/4** (0/1 gate) — at least 3 of the 4 reality dimensions hold

```markdown
### Pain T-001: <name>
- Frequency: 8 — 3 channels independently mentioned, local forum 7 threads + FB 1 ad + interview confirmation
- Impact: 7 — affects roughly all adult residents who need a local trades match; high frequency, low per-event cost
- AI-Feasibility: 3 — pure software / aggregation layer
- Product-Reality: 3 — 4/4 reality dimensions hold (findable / valuable / data-controllable / low 3rd-party dependency)
- Total: 9.0
```

#### "AI-Feasibility" rubric (0-3)

| Score | Definition | Example |
|-------|-----------|---------|
| **3** | Pure software / info layer / data aggregation, fully AI-buildable | Local services match, info aggregator |
| **2** | Mostly software + minor offline / light human ops | Remote-coordination service with a local fulfillment partner |
| **1** | Mostly software + key external data / supply / license dependency | Insurance comparison (needs carrier data) |
| **0** | Mostly offline, software is incidental | Physical retail gap, civic infrastructure → **does NOT enter scored.md** |

#### "Product-Reality" rubric (0-3)

Per `docs/PRODUCT_SCOPE.md` second hard constraint — 4 dimensions, each met = +1, capped at 3:

1. **Findable** — users can discover the tool when they have the need (not a dead-end like a fraud-prevention tool)
2. **Reasonable cash-in frequency** — monthly or quarterly minimum, not yearly
3. **Cold-start data is controllable** — public data / your assets / user-contributed (not external batch cooperation)
4. **Low 3rd-party dependency** — core function doesn't require ongoing cooperation from medical / government / large enterprise

**Pre-filter:** at least 3 of 4 must hold to enter `scored.md`. 4/4 = score 3, 3/4 = score 2.

**Top-N gate:** to be recommended in RES Top-N, a pain must have **AI-Feasibility ≥ 2 AND Product-Reality ≥ 2**.

### Total score formula

`Total = (Frequency + Impact + AI-Feasibility × 3.33 + Product-Reality × 3.33) / 4`

Round to 1 decimal.

### graded.md structure

Sorted by total score descending, with signal grade tag:

```markdown
| Rank | ID | Pain | Total | Signal |
|------|----|------|-------|--------|
| 1 | T-005 | <name> | 8.3 | strong (4 channels) |
| 2 | T-001 | <name> | 7.2 | strong (3 channels) |
```

Top-N region (passing both Top-N gates) marked separately at the top.

## Invariants

- **Both hard thresholds applied as pre-filter** — fail either → not in `scored.md`
- **Score traceability** — every axis followed by a one-line citation
- **Signal grading per CHANNELS.md section 3** — no improvising
- **AI-Feasibility on the 0-3 rubric**, not "feels like a 2"
- **Product-Reality scored against the 4-dimension rubric**, not gut feel
- **Top-N gate enforced** — AI-Feas. ≥ 2 AND Product-Reality ≥ 2
- **Source links preserved** — every pain in themes.md has at least 1 link back to `data/raw/`
- **Raw data is immutable** — `data/raw/` is read-only for this Task

## Planned File Changes

New:
- `data/processed/{{CYCLE_PERIOD}}-themes.md`
- `data/processed/{{CYCLE_PERIOD}}-scored.md`
- `data/processed/{{CYCLE_PERIOD}}-graded.md`

## Eval / Test Commands

```bash
ls data/processed/{{CYCLE_PERIOD}}-themes.md
ls data/processed/{{CYCLE_PERIOD}}-scored.md
ls data/processed/{{CYCLE_PERIOD}}-graded.md

# Every pain entry should have at least one source link
grep -c "https://\|data/raw/" data/processed/{{CYCLE_PERIOD}}-themes.md
```

## Acceptance

- All 3 processed files exist
- `themes.md` groups pains by theme; every pain has ≥ 1 source link; "Eliminated candidates" section present with reason per item
- `scored.md` — every pain has all 4 axes filled with one-line citations
- `graded.md` ranked by total score; signal grade tagged; **Top-N region marked separately (AI-Feas. ≥ 2 + Product-Reality ≥ 2)**
- {{OWNER_NAME}} spot-checks 5 pains and confirms grouping is fair + scoring has citations + threshold filtering is reasonable

## Progress Log
- {{TODAY}} draft created

## Blockers
- blocker_type: none
- description: none
- impact: none
- next_action: wait for TASK-001 + TASK-002 to complete

## Decisions Made In-Task
(Filled during execution.)

## Eval Results
(Filled at close-out.)

## Evidence / Artifacts
(Filled at close-out.)

## Follow-up Tasks
- TASK-004-write-first-res

## Completion Summary
(Filled at close-out.)
