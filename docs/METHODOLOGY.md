# Methodology — the full 5-step cycle

> Read this once to understand what the skill is doing. The TL;DR is at the top of `README.md`; this doc is the long form.

## The problem this solves

Indie developers waste enormous time building products nobody asked for. The standard alternatives — large-scale user research, surveys, paid market reports — are either too expensive or too easy to fake. For a target market of 5,000-200,000 people (a city, town, or geographic community), neither extreme works.

This methodology is the cheap, repeatable middle: **listen to many channels, cross-validate, filter hard, output a small Top-N**.

## The cycle

One full cycle = one quarter (typically). Each cycle has 5 sequential steps, mapped to 5 Tasks:

```
Task 01 ─── Online channel sweep
              ↓
Task 02 ─── Offline channel sweep (semi-private + interviews)
              ↓
Task 03 ─── Aggregate, filter through 2 hard thresholds, score survivors
              ↓
Task 04 ─── Write a structured RES report
              ↓
Task 05 ─── Append Top-N to downstream idea pool
```

Each Task has its own template under `templates/plans/`. You don't skip Tasks; you may compress them (e.g., do Task 02 in parallel with Task 01) but each must produce its named output.

## Step 1 — Online channel sweep

**Goal:** capture raw complaints from publicly accessible web channels in your area.

**Channel types you should cover** (see `templates/docs/CHANNELS.md`):
- Local subreddit (`r/<yourcity>` or `r/<region>` searched for your city name)
- Local news website comment sections
- Local forum / message-board (every region has one — find yours)
- Local-classifieds site (look at "wanted" categories — empty wanted-categories are negative-evidence signals)
- Google Maps reviews of local businesses (filter ≤2 stars; the complaints reveal market gaps)
- Search-intent sources (Google Trends + AnswerThePublic for "<your area> + question words")
- Your own search analytics if you have a local site (Google Search Console, Plausible, etc.)

**Output:** `data/raw/<channel>/<cycle>.md` files. Each file contains:
- Original posts/comments verbatim (anonymized usernames)
- Source URL or screenshot path
- Collection date
- Numbered pain candidates (P1, P2, ...) with one-line pain summary

**Realistic expectations:**
- Some channels will be inaccessible to your collector (auto tools blocked; paywalls; JS-rendered sites). When that happens, mark the channel `BLOCKED`, write what blocked it, and either skip or hand off to a human collector.
- A first-cycle online sweep typically yields 20-50 raw pain candidates.

## Step 2 — Offline channel sweep

**Goal:** triangulate online signals with channels that web tools can't reach.

**Three channels:**
1. **Local Facebook groups** (semi-private — the user/owner must collect manually)
   - Strategy A: scroll through the past 3 months of high-engagement posts, capture "complaint / asking-for-recommendation / search-for-something" posts
   - Strategy B (better): write one open-ended question post asking "what are you trying to do but can't get done?" — see `templates/docs/CHANNELS.md` Appendix A for a template post
2. **Friend / neighbor interviews** (5-10 people, casual conversations)
   - One open question: "What's something you wished worked better in <area> over the last year?"
   - Follow-up probes: how often, how bad, how do you currently work around it, what does it cost you (time/money)
3. **Local merchant interviews** (3-5 small business owners)
   - The single most valuable channel for B2B pains
   - Two questions: "What's the most frustrating thing about running your business here?" + "What does this town need that nobody's built?"

**Output:** `data/raw/facebook/<cycle>-<group>.md`, `data/raw/interviews_friends/<cycle>.md`, `data/raw/interviews_merchants/<cycle>.md`.

**Critical:** offline channels are SLOW. Budget 2-4 weeks for FB post replies + interview scheduling. Don't block Step 3 waiting for them to be perfect — start Step 3 with what you have, mark v0.1 as "online-only," and re-run when offline data arrives to produce v1.0.

## Step 3 — Aggregate + double hard filter + 4-axis scoring

**This is the most important step.** Most indie founders skip it ("I know what's painful, let me just build"). That's why most products fail.

### 3a. Theme grouping

Combine all P-numbers from raw data into themes:

> Theme: Local Service Discovery
> - P-CL-001 (forum: classifieds-wanted-services empty)
> - P22 (forum thread: "anyone know a good [trade]?")
> - P25 (forum thread: "where's a cleaner who'll also haul trash")
> - P27 (forum: 6+ "looking for ..." threads)
> Cross-channel evidence count: 2 (forum + classifieds-empty as negative evidence)

Output: `data/processed/<cycle>-themes.md` (or `themes-v0.1` if offline data missing).

### 3b. Apply Hard Threshold 1 (AI-buildable)

For each theme/pain, ask: **Can the user solve this with AI-assisted software development alone?** If solving it requires:
- Physical infrastructure (e.g., "we need a Costco")
- Government policy change
- Supply chain (e.g., "we need more rental units")
- Professional licensing (e.g., medical/legal services)
- Large-scale operations (e.g., logistics network)

→ The pain FAILS this filter. Move to "eliminated candidates" with reason. Do NOT score it.

In a typical cycle, **40-55% of raw pains fail here.**

### 3c. Apply Hard Threshold 2 (product-viable, ≥3 of 4)

For each survivor, score 4 reality dimensions (each 0/1, need ≥3 = pass):

1. **Users can find the tool when they need it** — fail if the tool only matters before the user knows it should
2. **Value redemption frequency ≥ monthly** — fail if users only use it once a year
3. **Cold-start data/supply is publicly accessible OR user-contributed** — fail if it requires institutional cooperation to start
4. **Low third-party dependence** — fail if core function needs gov/medical/large-corp ongoing cooperation

→ Pains failing 2+ dimensions get eliminated with reason. Of pains that survived filter 1, **typically 50-80% fail filter 2.**

A first cycle of 30-40 raw pains often yields just **1-3 survivors after both filters.** This is normal and healthy.

### 3d. Score survivors on 4 axes

Each survivor gets:

| Axis | Range | What it measures |
|------|-------|------------------|
| **Frequency** | 0-10 | How many independent sources mention it |
| **Impact** | 0-10 | How many people × how badly affected |
| **AI Feasibility** | 0-3 | How cleanly AI alone can build the solution |
| **Product Reality** | 0-3 | Reality dimensions passed (0-3 from previous step, capped at 3) |

**Total score formula:**

```
total = (frequency + impact + AI_feasibility × 3.33 + product_reality × 3.33) / 4
```

Each dimension MUST have a one-line citation. "Frequency 8 — 6 forum threads + 0 classifieds-wanted ads (negative evidence) + 1 merchant interview confirmation."

Output: `data/processed/<cycle>-scored.md`.

### 3e. Signal grading

Independent of score, every pain gets a **signal strength**:

- **Strong signal** — ≥3 independent channels confirm
- **Medium signal** — 2 channels confirm
- **Weak signal** — 1 channel high-frequency
- **Unverified** — 1 channel single mention OR owner intuition only

A pain can have a high score AND weak signal — that means "this is worth chasing but go validate before committing." `Top-N = score >= threshold AND signal in {strong, medium}`.

Output: `data/processed/<cycle>-graded.md` (sorted by score, with signal labels).

## Step 4 — Write the RES report

The RES (Research Report) is the formal artifact this methodology produces each cycle. Use `templates/docs/RES-template.md`. It must contain:

- **Metadata** — cycle period, channels covered, who collected what
- **Method** — exact channels + collection strategy + anonymization confirmation
- **Findings** — Top-N table with score breakdown + evidence links
- **Recommendations** — for each Top-N pain, suggest a `[hypothesis, unverified]` MVP shape
- **Open questions** — what this cycle couldn't answer; what next cycle should focus on
- **Signal disclosure** — explicit statement that this is signal aggregation, not validated user research

Output: `docs/research/RES-NNNN-<short-name>-<cycle>.md`.

## Step 5 — Feed the downstream pool

Append Top-N to your designated downstream `IDEAS.md` (or wherever your team's idea pool lives). Each entry must:

- Backlink to the RES report
- Carry forward signal strength + score
- Include `[hypothesis, unverified]` tag for the suggested product direction
- Note status: "candidate, awaiting decision"

Don't delete or modify existing entries in the pool. This is append-only.

After this step, the cycle is complete. The next cycle starts when you decide.

## What this methodology won't tell you

- Market sizing (how big is this market?)
- Pricing (what would users pay?)
- Specific product UX (what does the matching screen look like?)
- Competitive deep-dive (what are competitors doing in detail?)

These are downstream questions. The methodology hands you a Top-N list of pains worth investing more research into. It doesn't pre-answer the deeper market questions.

## Cross-cycle compounding

Methodology is designed for repeat cycles. The compounding benefits:

- **Trend detection**: a pain that ranks #5 in Q1 and #2 in Q3 is climbing — pay attention
- **Channel calibration**: which channels produced the most useful signal? Strengthen them; deprioritize weak ones
- **Method improvements**: each Incident report sharpens the next cycle's collection strategy
- **Local network**: friend + merchant interviewees become repeat sources, raising signal quality over time

Plan to run for 3+ cycles before judging the methodology's value. A single cycle is a snapshot; trends only emerge with repetition.
