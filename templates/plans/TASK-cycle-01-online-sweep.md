# TASK-cycle-01-online-sweep

> **Template note:** Cycle Task 1 of 5. Copy to `plans/active/TASK-001-online-channels-sweep.md` (or appropriate cycle number) and replace placeholders.

## Metadata
- status: `draft`
- owner: agent
- parent_milestone: milestones/Mx-{{TARGET_AREA}}-{{CYCLE_PERIOD}}-sweep.md
- created_at: {{TODAY}}
- last_updated_at: {{TODAY}}
- priority: P1
- depends_on:
  - none (first Task in cycle; depends only on `docs/CHANNELS.md` being filled in)

## Goal

Sweep all online channels marked `Status: active` in `docs/CHANNELS.md` for the {{CYCLE_PERIOD}} window. Each channel produces one anonymized raw-data archive at `data/raw/<channel>/{{CYCLE_PERIOD}}.md`, providing the evidence base for downstream theme aggregation and scoring.

## Non-goals
- No theme aggregation (TASK-003)
- No scoring (TASK-003)
- No RES report (TASK-004)
- No offline channel collection (TASK-002, human-owned)
- No personal-data scraping — phone / email / address must be stripped before archiving (GOLDEN_PRINCIPLES #2)

## Context

This is the cycle's first collection Task. Quality here caps every downstream step — bad data = bad scoring = bad Top-N = wasted Owner time on false signals.

Each online channel has its own strategy in `docs/CHANNELS.md` (CH-001 through CH-008 in the default template). Strategies must be followed verbatim — same keywords, same time window, same depth — so cross-cycle comparison is meaningful.

When an online channel turns out to be agent-inaccessible (bot blocks, JS rendering, paywalls), do NOT fake the collection. Write a BLOCKED archive with the failure reason. Decide with {{OWNER_NAME}} whether to (a) reroute to human collection, (b) accept reduced coverage this cycle, or (c) deprecate the channel.

## Inputs
- `docs/CHANNELS.md` (CH-001 ~ CH-008 strategies and field definitions)
- `docs/GOLDEN_PRINCIPLES.md` (anonymization + traceability rules)
- Web tools available to the agent (WebFetch, WebSearch, MCP servers if configured)

## Outputs

One markdown archive per active online channel:

```
data/raw/<channel-slug>/{{CYCLE_PERIOD}}.md
```

Each record uses the unified field set:
- Channel ID (CH-NNN)
- Source URL (if applicable)
- Collection timestamp (YYYY-MM-DD HH:MM)
- User identifier (anonymized: `<channel>_user_NNN`)
- Original quote (≤ 200 words, verbatim — no paraphrasing)
- Pain candidate flag (yes / no / uncertain) — one-line note
- Notes (access limits, capture failures, etc.)

For BLOCKED channels: write the same file with a single section `# BLOCKED — <channel>` containing reason, attempted method, suggested next-cycle action.

## Invariants

- **Truthfulness:** every record traces to a source URL or screenshot. No AI-generated or AI-inferred records.
- **Anonymization:** usernames + personal info stripped BEFORE writing to disk.
- **Strategy consistency:** keywords / time windows / depth follow `docs/CHANNELS.md` exactly. Deviations require updating CHANNELS.md first.
- **Cross-cycle reproducibility:** same channel, future cycles must use the same strategy.
- **No silent skips:** inaccessible channels get a BLOCKED archive, not omission.

## Planned File Changes

New (no existing files modified):
- `data/raw/<channel-slug>/{{CYCLE_PERIOD}}.md` — one per active online channel

## Eval / Test Commands

```bash
# Confirm one archive per active online channel
ls data/raw/*/{{CYCLE_PERIOD}}.md

# Spot-check anonymization (should return no matches)
grep -rE "[0-9]{3}-[0-9]{3}-[0-9]{4}|[a-z0-9._-]+@[a-z0-9.-]+\.[a-z]+" data/raw/
```

## Acceptance

- Every active online channel has a `{{CYCLE_PERIOD}}.md` file (BLOCKED archives count if reason is recorded)
- Each record contains all 6 unified fields (channel ID, URL, timestamp, anon-id, original quote, pain flag)
- Sample 20 records — every one traceable back to a working source URL or screenshot path
- Anonymization grep returns zero matches
- Per-channel record count ≥ 5, OR the channel is explicitly flagged as "low-sample" with reason

## Progress Log
- {{TODAY}} draft created

## Blockers
- blocker_type: none
- description: none
- impact: none
- next_action: wait for {{OWNER_NAME}} to greenlight start

## Decisions Made In-Task
(Filled during execution.)

## Eval Results
(Filled at close-out.)

## Evidence / Artifacts
(Filled at close-out — list all archive paths produced.)

## Follow-up Tasks
- TASK-003-aggregate-and-score (depends on this + TASK-002)

## Completion Summary
(Filled at close-out.)
