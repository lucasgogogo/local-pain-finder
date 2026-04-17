# M1-{{TARGET_AREA}}-first-sweep

> **Template note:** First-cycle Milestone. Copy to `milestones/M1-{{TARGET_AREA}}-first-sweep.md` and replace placeholders. After cycle 1, future cycles can reuse the same shape (M2, M3, ...) with `Mx-{{TARGET_AREA}}-{{CYCLE_PERIOD}}-sweep.md`.

---

## Metadata
- status: `planned`
- owner: human ({{OWNER_NAME}}) + agent
- created_at: {{TODAY}}
- last_updated_at: {{TODAY}}
- target_window: {{CYCLE_PERIOD}}
- parent_product_doc: docs/PRODUCT_SCOPE.md

## Objective

Run the first complete pain-discovery cycle for {{TARGET_AREA}}: collect raw data from active channels in `docs/CHANNELS.md`, aggregate into themed pain points, score against both hard thresholds, produce a RES report with Top-N candidates, and append qualifying candidates to {{DOWNSTREAM_CONSUMER}}.

## Why this milestone exists now

This is the engine's first run. Everything downstream — score calibration, channel reliability, signal grading, Top-N quality — depends on the first cycle running end-to-end at least once. Until cycle 1 closes, nothing else in this project can be tuned with real evidence.

## Included
- Online channel sweep (agent-collected channels in `docs/CHANNELS.md`)
- Offline channel sweep ({{OWNER_NAME}}-collected: Facebook groups + interviews)
- Theme aggregation + double hard threshold filter + 4-axis scoring
- Write RES-0001-{{TARGET_AREA}}-{{CYCLE_PERIOD}}.md
- Append Top-N to {{DOWNSTREAM_CONSUMER}} (append-only)

## Explicitly Excluded
- Building any of the discovered products (out of scope for this project — handled downstream)
- Modifying any other project's files beyond {{DOWNSTREAM_CONSUMER}}
- Statistical validation / formal user research (this engine produces signal aggregation, not market validation)

## Exit Gates
- [ ] All active channels in `docs/CHANNELS.md` have a `data/raw/<channel>/{{CYCLE_PERIOD}}.md` file (blocked channels must record reason — no silent skips)
- [ ] `data/processed/{{CYCLE_PERIOD}}-themes.md` + `-scored.md` + `-graded.md` all exist
- [ ] `docs/research/RES-0001-{{TARGET_AREA}}-{{CYCLE_PERIOD}}.md` reaches `completed`
- [ ] Top-N pains appended to {{DOWNSTREAM_CONSUMER}} with full evidence links
- [ ] Each pain in Top-N traces back to ≥ 1 raw evidence link (GOLDEN_PRINCIPLES #1)
- [ ] Anonymization spot-check passes (no plaintext personal info in any `data/raw/` file)

## Required Workstreams
- Online channel collection
- Offline channel collection (interviews + Facebook)
- Aggregation + scoring
- Reporting + downstream feed

## Key Task Links
- TASK-001-online-channels-sweep
- TASK-002-offline-channels-sweep
- TASK-003-aggregate-and-score
- TASK-004-write-first-res
- TASK-005-feed-downstream

## Dependencies
- `docs/CHANNELS.md` filled in with real {{TARGET_AREA}} channels (no `<TBD>` placeholders left)
- `docs/PRODUCT_SCOPE.md` reviewed and approved by {{OWNER_NAME}}
- {{DOWNSTREAM_CONSUMER}} path exists and is writable

## Risks
- Some channels may be agent-inaccessible (bot blocks, JS rendering, paywalls) — mitigation: explicitly mark BLOCKED, fall back to {{OWNER_NAME}} manual collection or accept reduced channel count
- Single-channel dominance bias if multiple channels block — mitigation: signal grading downgrades pains seen in only one channel
- Interview sample too small in cycle 1 — mitigation: accept lower confidence, flag pains as "promising but unverified"

## Open Questions
- How many cycles before scoring rubric stabilizes? (review after cycle 3)
- Which channels deserve depth vs. deprecation? (decided in each RES "Process improvements" section)

## Completion Summary
<Filled at close-out.>

## Change Log
- {{TODAY}} — Created M1 from skill template
