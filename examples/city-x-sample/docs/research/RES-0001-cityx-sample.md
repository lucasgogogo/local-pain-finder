# RES-0001-cityx-2026-Q2

> **Sample RES report.** This is what `docs/research/RES-NNNN-<area>-<cycle>.md` looks like at the end of TASK-004. Trimmed for the example — a real RES is typically 8-15 pages.

---

## Metadata

- RES number: 0001
- Status: completed
- Date: 2026-04-30
- Cycle: 2026-Q2
- Owner: Pat (with agent assistance)
- Related milestone: M1-cityx-first-sweep
- Channels covered: 11 inventoried, 5 produced data (1 primary + 1 supplementary online + 2 interview channels + 1 FB group), 6 BLOCKED

## Context

First cycle of the City X pain finder. Goal: validate the engine end-to-end, learn which channels are real, produce the first defensible Top-N candidate for downstream.

## Questions this cycle aimed to answer

1. What are the top pain points among City X residents this quarter?
2. Which of those are AI-buildable AND product-viable?
3. What's the strongest signal we have, and how strong is it really?

## Method

### Cycle period
2026-04-15 to 2026-04-29

### Channels collected (with status)

| Channel | Status | Collector | Volume |
|---------|--------|-----------|--------|
| CH-001 City X subreddit | BLOCKED | agent | 0 |
| CH-002 Regional subreddit | BLOCKED | agent | 0 |
| CH-003 Local newspaper | BLOCKED | agent | 0 |
| CH-004 Regional headlines | active | agent | 18 headlines |
| CH-005 Google Maps | BLOCKED | agent | 0 |
| CH-006 Search intent | BLOCKED | agent | 0 |
| CH-007 Own search analytics | BLOCKED (auth pending) | Pat | 0 |
| CH-008 Community website | active | agent | 60+ records |
| CH-009 Facebook groups | active | Pat | 1 question post + replies; 12 thread reviews |
| CH-010 Friend interviews | active | Pat | 3 interviews |
| CH-011 Merchant interviews | active | Pat | 2 interviews |

### Anonymization confirmation
All raw data anonymized per GOLDEN_PRINCIPLES #2. Spot-check passes (no plaintext personal info in any `data/raw/` file).

### Filters applied
- Hard threshold 1 (AI-buildable): applied
- Hard threshold 2 (Product Reality ≥ 3/4): applied

## Findings

### Pain themes identified

7 themes surfaced from raw data: local services match, retail gaps, civic / municipal, healthcare wait visibility, family / eldercare coordination, secondhand market frictions, insurance pricing opacity.

### Top-N pains (after both hard filters)

| Rank | ID | Pain | Frequency | Impact | AI-Feas | Prod-Real | Total | Signal |
|------|----|------|-----------|--------|---------|-----------|-------|--------|
| 1 | T-001 | Local services match (cleaners + plumbers + trades) | 9 | 8 | 3 | 3 | 9.5 | medium |

### Per-pain detail

#### T-001 — Local services match

- **Theme:** Local services
- **Description:** City X residents have no standardized way to find vetted local trades (cleaners, plumbers, hairdressers, contractors). Current paths: ask the local community forum, post in Facebook groups, ask friends. The classifieds "Service Wanted" subcategory sits perpetually empty — itself reverse evidence that a structured matching tool would unlock latent demand.
- **Evidence:**
  - Community website (CH-008): 7 "looking for a cleaner / plumber / contractor" threads in 12 months, with 3-15 replies each (`data/raw/cityx_community/2026-Q2-discussions.md`)
  - Facebook group (CH-009): 5 question-post replies independently mentioned "finding a reliable [service] is the worst part of living here" (`data/raw/facebook/2026-Q2-buyandsell.md`)
  - Friend interviews (CH-010): 3 of 3 friends spontaneously raised "finding a [service]" as a recent frustration (`data/raw/interviews_friends/2026-Q2.md`)
  - Merchant interviews (CH-011): 2 service-category merchants confirmed "lead generation is the hardest part of running this business; word of mouth alone isn't enough" (`data/raw/interviews_merchants/2026-Q2.md`)
- **Score breakdown:**
  - Frequency 9 — 4 channels independently confirm; community site has 7 separate threads
  - Impact 8 — affects all adult residents needing services (~30,000 people); high frequency, moderate per-event cost in time
  - AI-Feasibility 3 — pure software / aggregation layer
  - Product-Reality 3 — 4/4 dimensions hold (findable via Pat's existing site + SEO; high cash-in frequency; cold-start data controllable through Pat's merchant network; low 3rd-party dependency)
- **Signal strength:** medium (4 channels cross-confirm, but only 2 of those are independent of each other in topic framing)
- **MVP shape `[hypothesis, unverified]`:** Web app for "find a cleaner in City X" — cleaner profiles + verified reviews + transparent pricing + real-time availability. Single category first, expand to plumbers / hairdressers / contractors after 4-8 weeks of category-1 traction. Cold-start by inviting 5-10 cleaners from Pat's existing merchant network.
- **Cold-start strategy `[hypothesis, unverified]`:** Demand side — route from Pat's secondhand-goods site traffic + SEO-capture forum threads about finding services. Supply side — direct invite to Pat's existing merchant relationships first; expand by referral.
- **Key risks:**
  - Supply-side: in a small city some cleaners already have all the work they need; opt-in incentives may need to include "free for first 6 months" or similar
  - Demand-side: residents accustomed to forum-asking may not change behavior; SEO + Pat's site are key trust bridges
  - Stickiness: single-use risk after finding one cleaner; mitigated by shipping category 2 within 4-8 weeks

### Eliminated candidates

| ID | Pain | Failed | Why |
|----|------|--------|------|
| T-002a | Retail (Costco-like) gap | Hard #1 (AI-buildable) | Physical infrastructure, software is incidental |
| T-002b | Healthcare clinic wait visibility | Hard #2 (Product Reality) | Requires ongoing clinic cooperation (3rd-party dependency) |
| T-003 | Civic complaints aggregation | Hard #2 | Low cash-in frequency; municipal cooperation needed |
| T-004 | Family / eldercare coordination | Hard #1 | Mostly offline; software is incidental |
| T-005a | Secondhand market polish | Hard #2 | Pat's existing site already serves this — no new opportunity |
| T-005b | Insurance pricing transparency | Hard #2 | Requires carrier data cooperation |
| T-006 | Remote-coordination for off-site family | Hard #2 | Sub-case of T-001 if approached as a feature, not a standalone product |
| T-007 | Local policy aggregator | Hard #2 | Low frequency; municipal cooperation needed |

### Promising but unverified

T-002b (healthcare wait visibility): scored well on AI-Feasibility but Product Reality fails on 3rd-party dependency. Worth re-examining cycle 3 if a clinic spontaneously reaches out — flag for opportunistic re-evaluation, not pursue.

## Recommendations

### Top-N for downstream pool

- T-001 → append to `../CityX-Ideas/IDEAS.md` as sole candidate from cycle 1 (with hypothesis tags preserved)

### Process improvements (next cycle)

- CH-001/002/003 (Reddit + newspaper): need Pat to either set up authenticated MCP access or accept manual collection. Decision in next planning round.
- CH-005/006 (Maps + Trends): defer indefinitely — agent-inaccessible without paid tooling, low ROI for the effort
- CH-007 (own search analytics): Pat to set up MCP credentials before cycle 2 — likely high-value channel
- CH-008 (community website): increase depth to top 50 threads next cycle (was 30)
- CH-009 FB question post: keep — produced 5 high-quality replies; maintain weak-promise wording

### Open follow-up Tasks

- TASK-006-cycle2-channel-recovery: Pat decides Reddit/newspaper path before 2026-Q3 cycle starts

## Open questions

- Is T-001 stickiness real or do users churn after one successful match? (resolves only after MVP launches downstream)
- Is the City X community website's signal density typical or unusual for small cities? (resolves only by running the engine in another small city for comparison)

## Cross-cycle comparison

First cycle, no comparison available.

## Signal disclosure

This report represents **signal aggregation across multiple channels**, NOT statistically validated user research. Signal grades indicate evidence strength, not market validation. Top-N pains are candidates for further investigation, NOT proven business opportunities.

## Next actions

- [x] Append T-001 to `../CityX-Ideas/IDEAS.md` (TASK-005)
- [ ] Schedule cycle 2 (target: 2026-Q3, start week of 2026-07-15)
- [ ] Resolve CH-001/002/003 channel access decision before cycle 2
- [ ] Pat sets up CH-007 MCP auth before cycle 2

## Completion summary

Cycle 1 validated the engine end-to-end with one high-quality survivor (T-001). The double hard threshold filtered 7 candidates down to 1 — the expected throughput in a small market. Channel reality was harsher than planned (6 of 11 BLOCKED), but the single dominant local community site carried the cycle. Interview data graduated T-001's signal from weak to medium and locked Product Reality at 4/4.

T-001 is now the sole candidate in `../CityX-Ideas/IDEAS.md` cycle-1 batch. Pat decides downstream whether and when to build.
