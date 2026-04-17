# TASK-xxx-<short-name>

> **Template note:** Standard Task shell. When opening a new Task, copy this file to `plans/active/TASK-xxx-<short-name>.md` and replace each `<...>` placeholder.

---

## Metadata
- status: `draft`   <!-- lifecycle: draft → ready → running → blocked → review → merged → archived -->
- owner: <human | agent | team>
- parent_milestone: milestones/Mx-<short-name>.md
- created_at: YYYY-MM-DD
- last_updated_at: YYYY-MM-DD
- priority: P0 | P1 | P2 | P3
- depends_on:
  - <TASK-... or ADR/RES/INC id>

## Goal
<One sentence: after this Task, what changes in the world? Observable.>

## Non-goals
- <thing not handled here>
- <thing deferred to a later Task>

## Context
<Background. Motivation. What part of the system this touches. Enough that a future reader cold-starts.>

## Inputs
- <relevant doc path>
- <sample data / fixture>
- <upstream API / data source>

## Outputs
- <file / doc / artifact that should exist after this Task>

## Invariants
- <rule that must stay true throughout execution>
- <boundary that must not be crossed>

## Planned File Changes
- <path/to/file.ext>
- <docs/...>

## Eval / Test Commands
```bash
# example
ls data/raw/<channel>/<cycle>.md
```

## Acceptance
- <observable pass/fail condition 1>
- <observable pass/fail condition 2>

## Progress Log
- YYYY-MM-DD Task draft created
- YYYY-MM-DD entered running
- YYYY-MM-DD entered review

## Blockers
- blocker_type: missing_rule | missing_capability | bad_scope | real_bug | none
- description: <real problem if blocked>
- impact: <what can't proceed because of this>
- next_action: <open Research Task / open new dependency Task / shrink scope / fix in place>

## Decisions Made In-Task
- <decision + reason>

## Eval Results
- <command>: pass / fail
- notes: <brief>

## Evidence / Artifacts
- <output file path>
- <screenshot path>

## Follow-up Tasks
- <TASK-...>

## Completion Summary
<What was delivered, what wasn't, what's now Follow-up. Filled only at close-out.>

---

## Usage rules

1. **One Task = one thing.** If `Goal` lists multiple things, split.
2. **Non-goals must be real** — they prevent scope creep.
3. **Invariants must be checkable** — agent self-checks against them during execution.
4. **Acceptance must be verifiable** — every line is "passed / not passed".
5. **Progress Log = key state changes only**, not a stream-of-consciousness journal.
6. **Blockers must be classified** into one of the four types.
7. **Completion Summary is filled at close-out**, not pre-filled.

## Mechanism trigger boundaries

- New fact, but rule not yet stable → open a **Research** (`docs/research/RES-xxx.md`).
- This Task changes a long-term system rule → open or update an **ADR** (`docs/decisions/ADR-xxx.md`).
- This Task can't proceed for a structural reason → status `blocked`, fill `Blockers`.
- This Task uncovers a data-pollution / regression incident → open an **Incident** (`docs/incidents/INC-xxx.md`).

## Archive flow

After Acceptance passes:
1. Fill `Completion Summary` and `Eval Results`.
2. Move file from `plans/active/` to `plans/completed/`.
3. Update parent Milestone with this Task's status.
4. If all Tasks in the Milestone are done → set Milestone status to `completed`.
