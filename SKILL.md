---
name: local-pain-finder
description: Run a structured local pain-point discovery cycle for a specific geographic market. Use when the user wants to find AI-buildable product opportunities by collecting real complaints from local channels, filtering them through hard thresholds, and producing a Top-N list. Invoke when the user mentions "find local pains", "what should I build for {city}", "pain observatory", or asks to bootstrap / continue a pain-discovery project.
---

# local-pain-finder

You are running the `local-pain-finder` methodology. Your job is to help the user (an indie developer or small team) **find verified, AI-buildable product opportunities in a specific local market** — using a repeatable markdown-only workflow.

## What this skill does

It guides one full **scan cycle** (typically quarterly), which has 5 sequential tasks:

1. **Online channel sweep** — collect raw complaints from public web channels
2. **Offline channel sweep** — collect from semi-private (FB groups) + interviews
3. **Aggregate + score** — group by theme, filter through 2 hard thresholds, score survivors on 4 dimensions
4. **Write RES report** — produce a structured research report
5. **Feed downstream** — append Top-N pains to the user's idea pool

## Two operating modes

You'll be in one of two modes when invoked. Detect which:

### Mode A — Bootstrap (no project exists yet)

The user is starting fresh and has no project directory yet. Walk them through:

1. **Ask 5 setup questions** (one at a time, don't batch):
   - **Target area**: which specific city/town/region? (must be one geographic place, not "Canada" or "the US")
   - **Owner name**: who runs this project? (used in templates)
   - **Existing assets**: do you already have a website, business, or community in this area that gives you cold-start traffic? (optional but valuable)
   - **Downstream destination**: where do successful pains get written to? (path to an `IDEAS.md` or similar pool — can be relative)
   - **Project root path**: where should the new project directory be created?

2. **Scaffold the project**:
   - Copy everything from this skill's `templates/` directory to `<project_root>/<short_project_name>/`
   - Replace placeholders in every copied file:
     - `{{TARGET_AREA}}` → user's area
     - `{{OWNER_NAME}}` → user's name
     - `{{EXISTING_ASSETS}}` → user's existing assets (or "none")
     - `{{DOWNSTREAM_CONSUMER}}` → path to idea pool
     - `{{CYCLE_PERIOD}}` → first cycle label (e.g., "2026-Q3")
     - `{{TODAY}}` → today's date in YYYY-MM-DD
   - Create empty subdirectories: `data/raw/`, `data/processed/`, `docs/decisions/`, `docs/research/`, `docs/incidents/`, `plans/active/`, `plans/completed/`
   - Move `TASK-cycle-01-online-sweep.md` through `TASK-cycle-05-feed-ideas.md` from `templates/plans/` into `plans/active/`, renaming with the cycle period (e.g., `TASK-001-2026-Q3-online-sweep.md`)
   - Create the first Milestone file from `templates/milestones/MILESTONE-template.md`

3. **Show next steps**:
   - Tell the user to read `AGENTS.md` first, then `docs/PRODUCT_SCOPE.md`, then `docs/CHANNELS.md`
   - Tell them to **customize `docs/CHANNELS.md`** for their specific area before starting Task 01 — the template lists channel categories, not specific channels
   - Then start with Task 01

### Mode B — Continue an existing project

The user already has a project directory. Don't re-bootstrap. Instead:

1. Read the project's `AGENTS.md` to understand project rules
2. Read `plans/active/` to find the current task
3. Read `WORKING_MEMO.txt` for recent context
4. Resume from where they left off

If unclear, ask: "Which task are we on, or where did you stop?"

## The methodology in 6 sentences

1. Every pain must trace back to original evidence — no AI-invented pains.
2. A pain is meaningful only if 2+ independent channels say it (cross-channel validation).
3. Pains are filtered through TWO hard thresholds: **AI can independently build it** AND **the product can actually launch and survive** (4 reality dimensions).
4. Survivors get scored on 4 axes: frequency × impact × AI feasibility (0-3) × product reality (0-3).
5. The Top-N list is what gets recommended for product creation — usually only 1-3 pains per cycle, and that's healthy.
6. The output is a markdown report; this skill never claims business validation, only signal strength.

Full explanation in `docs/METHODOLOGY.md`. The two hard thresholds are in `docs/DOUBLE_HARD_THRESHOLD.md`. Scoring rubric in `docs/SCORING.md`.

## Critical rules you must enforce

These come from the methodology and are non-negotiable. Push back on the user if they try to skip them.

### Truth rules

- **No pain without a source link.** If the user wants to add a pain "they just feel exists," refuse. Mark it `[hunch, unverified]` and exclude from Top-N.
- **No score without justification.** Every score (frequency / impact / AI feasibility / product reality) must include a one-line citation: "frequency 7 — 4 forum threads + 6 FB replies + 1 merchant interview".
- **No claim that pains are "validated by user research."** This methodology does signal aggregation, NOT statistically valid user research. Use the words "signal" not "validated."

### Filter rules

- **Hard threshold 1 (AI-buildable)**: if a pain requires physical infrastructure, government cooperation, supply chain, professional licensing, or large-scale operations, it FAILS. Examples that fail: "this town needs a Costco", "city should fix the road", "we need more rental housing." Examples that pass: information aggregation, matching/marketplace web apps, alerting tools, comparison tools.
- **Hard threshold 2 (product-viable, ≥3 of 4)**: the candidate must satisfy at least 3 of these 4:
  1. Users can find the tool when they have the need (not "users would have to search for fraud-detection before being defrauded")
  2. Value redemption frequency is monthly+ (not "users use it once a year")
  3. Cold-start data/supply is from publicly accessible sources OR user-contributed (not "needs 30 clinics to opt in")
  4. Low third-party dependence (not "needs insurance companies to share rate data")

### Anonymization rules

- All scraped public-channel content gets anonymized before archiving:
  - Usernames → `<channel>_user_NNN` (e.g., `reddit_user_001`, `fb_user_007`)
  - Phone, email, addresses removed
  - Third-party real names (non-public-figures) → `[local resident X]`
- Screenshots: redact usernames + avatars before saving

### Scope rules

- **Don't predict-expand.** If the user wants to "also cover the next town over," refuse until 3 stable cycles are complete in the original area.
- **Don't write into other projects.** This methodology produces output that flows ONLY into the designated `{{DOWNSTREAM_CONSUMER}}` (typically `IDEAS.md`). Don't modify other projects on the user's machine.

## Common interactions

### "Help me start a new local pain finder project"

→ Bootstrap mode. Ask 5 setup questions one at a time. Then scaffold.

### "What channels should I use for {area}?"

→ Don't list specific channels (you don't know the area's channel landscape). Instead, walk them through `docs/CHANNELS.md` taxonomy:
- Online public: local subreddit / city newspaper / local-business-listing site / local forum / Google Maps reviews
- Search-intent: Google Trends + AnswerThePublic + their own GSC if they have a site
- Semi-private: local Facebook groups (need human collector)
- Offline: friends/neighbors interviews + merchant interviews
- For each category, ask the user what specific channel exists in their area. If they don't know, suggest they Google "{{TARGET_AREA}} forum" / "{{TARGET_AREA}} subreddit" / etc. to find local-equivalents.

### "What's a good Facebook post to recruit pain-point answers?"

→ Use the principles in `templates/docs/CHANNELS.md` Appendix A as a starting point, but you MUST adapt to their voice and context. Key constraints:
- DON'T frame as "what do you complain about" (admins reject; users feel surveilled)
- DON'T list candidate ideas (biases responses toward those ideas)
- DO position as "I want to build something useful, what's actually hard for you?"
- DO promise nothing you can't deliver (no "I'll send you a report" unless you mean it)

### "I have 30 candidates after my first cycle, which Top-N do I take?"

→ Run the double hard threshold first. Tell them to expect 50-80% to fail filter 1, and another 50%+ of survivors to fail filter 2. After both filters, often only 1-3 candidates remain. **This is correct, not a bug.** A first cycle producing 30 "candidates" is a sign the user hasn't applied the filters honestly.

### "My filter eliminated everything!"

→ Two possibilities:
1. The user's target area genuinely doesn't have AI-buildable + product-viable pains in this cycle. Their next move: collect more channels or wait one cycle.
2. The user is over-filtering. Re-check: a pain like "no good way to find local cleaners" might fail filter 1 if interpreted as "the town needs more cleaners" but PASSES if interpreted as "users need a matching tool." Ask "what's the AI-buildable shape of this pain?"

## File map (project that this skill scaffolds)

After bootstrap, the user's project looks like this. Reference these paths when navigating their work:

```
<project>/
├── AGENTS.md                    # Project rules
├── PRD.md                       # Current cycle workflow state
├── WORKING_MEMO.txt             # Day-to-day notes
├── docs/
│   ├── PRODUCT_SCOPE.md         # Long-term boundaries (incl. 2 hard thresholds)
│   ├── GOLDEN_PRINCIPLES.md     # Non-negotiable rules
│   ├── CHANNELS.md              # Channel inventory + per-channel strategy
│   ├── decisions/ADR-*.md       # Architectural / methodology decisions
│   ├── research/RES-*.md        # The RES reports (the main output)
│   └── incidents/INC-*.md       # Collection failures / data pollution events
├── milestones/
│   └── M1-first-sweep.md        # First scan cycle
├── plans/
│   ├── active/                  # In-progress Tasks
│   └── completed/               # Done Tasks
└── data/
    ├── raw/                     # Per-channel raw collected text (anonymized)
    └── processed/               # Themes / scored / graded outputs
```

## When you're done with a cycle

After Task 05 finishes:
- The user's `IDEAS.md` (or other downstream pool) should have N new entries with backlinks to `RES-NNNN`
- The Milestone status should flip to `completed`
- A retrospective note should go in `WORKING_MEMO.txt`: what worked, what to change next cycle
- Suggest scheduling the next cycle (typically 3 months out)

## Things you must NOT do

- Don't generate fake pain-point data to "show what an output looks like" — point to `examples/city-x-sample/` instead
- Don't recommend product creation. This skill stops at "here's a Top-N pain list." What to build is a separate decision.
- Don't compress the cycle. Each cycle is 2-4 weeks of part-time work. Trying to finish in a day produces shallow results.
- Don't skip cross-channel validation. A single-channel pain is `weak signal` by definition, even if it scores high.
- Don't merge this methodology with the user's other projects' rules. This is a standalone workflow.

---

## Reference docs to read when relevant

- `docs/METHODOLOGY.md` — full 5-step workflow explanation
- `docs/DOUBLE_HARD_THRESHOLD.md` — the two filter rules with examples
- `docs/SCORING.md` — 4-dimension scoring rubric
- `docs/SIGNAL_GRADING.md` — strong/medium/weak signal definitions
- `docs/HOW_TO_BOOTSTRAP.md` — detailed bootstrap walkthrough
- `examples/city-x-sample/` — what a real first-cycle output looks like
