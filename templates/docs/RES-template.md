# RES-NNNN-<short-name>-<cycle>

> **Template note:** Research report. The main artifact this project produces each cycle.
> Copy this template to `docs/research/RES-NNNN-<short-name>-<cycle>.md`. Replace placeholders.

---

## Metadata

- RES number: NNNN (zero-padded)
- Status: `draft` | `in_progress` | `completed`
- Date: YYYY-MM-DD
- Cycle: <cycle period, e.g., 2026-Q3>
- Owner: <human | agent | team>
- Related milestone: <link to milestone>
- Channels covered: <count, listed in Method section>

## Context

<Why this report exists. What triggered this cycle. Who is the consumer (typically the project owner). One paragraph.>

## Questions

<What questions did this cycle aim to answer? Usually:
- "What are the top pain points in {{TARGET_AREA}} this cycle?"
- "Which pains are AI-buildable AND product-viable?"
- "What's the strongest signal we have?"
List explicitly so the report is judged against its own goals.>

## Method

### Cycle period
<YYYY-MM-DD to YYYY-MM-DD>

### Channels collected (with status)

| Channel | Status | Collector | Volume collected |
|---------|--------|-----------|-----------------|
| Local subreddit | active / blocked | agent / human | <N posts> |
| Local forum | ... | ... | ... |
| ... | ... | ... | ... |

### Anonymization confirmation
<Confirm all raw data was anonymized per GOLDEN_PRINCIPLES #2.>

### Filters applied
- Hard threshold 1 (AI-buildable): applied
- Hard threshold 2 (product viability ≥3/4): applied

## Findings

### Pain themes identified

<Summary table grouping raw pains by theme.>

### Top-N pains (after both hard filters)

| Rank | ID | Pain | Frequency | Impact | AI Feas. | Prod. Real. | Total | Signal |
|------|----|----|-----------|--------|----------|-------------|-------|--------|
| 1 | T-001 | <name> | 8 | 8 | 3 | 3 | 9.0 | strong |
| 2 | T-002 | <name> | ... | ... | ... | ... | ... | ... |

### Per-pain detail (Top-N)

#### T-001 — <pain name>

- **Theme:** <theme>
- **Description:** <one paragraph plain-language description of the pain>
- **Evidence:**
  - <channel + count + sample quote with link>
  - <channel + count + sample quote with link>
- **Score breakdown:**
  - Frequency 8 — <citation>
  - Impact 8 — <citation>
  - AI Feasibility 3 — <citation>
  - Product Reality 3 — <citation>
- **Signal strength:** strong / medium / weak — <reason>
- **MVP shape `[hypothesis, unverified]`:** <one paragraph describing what an AI-buildable solution would look like>
- **Cold-start strategy `[hypothesis, unverified]`:** <how user/data acquisition starts>
- **Key risks:** <2-3 bullets>

(Repeat per Top-N pain.)

### Eliminated candidates (with reason)

<Brief table: pain name + which filter it failed + why.>

### Promising but unverified (high score, weak signal)

<Pains that scored high but only have weak/unverified signal — flag for next-cycle deeper investigation.>

## Recommendations

### Top-N for downstream pool
- <Pain T-XXX → suggest writing to {{DOWNSTREAM_CONSUMER}} as candidate>

### Process improvements (next cycle)
- <Channel X was useless this cycle, deprioritize>
- <Channel Y produced surprising signal, add depth>
- <Method change Z>

### Open follow-up Tasks
- <TASK-... — investigate Y>

## Open questions

- <Question 1 — what would resolve it?>
- <Question 2 — what would resolve it?>

## Cross-cycle comparison

<For first cycle: "first cycle, no comparison available." For later cycles: pain trend table.>

## Signal disclosure

> This report represents **signal aggregation across multiple channels**, NOT statistically validated user research. Signal grades indicate evidence strength, not market validation. Top-N pains are candidates for further investigation, NOT proven business opportunities.

## Next actions

- [ ] Append Top-N to {{DOWNSTREAM_CONSUMER}} (Task 05)
- [ ] Schedule next cycle (target: <date>)
- [ ] <other actions>

## Completion summary

<Filled when status → completed. What was learned overall this cycle.>
