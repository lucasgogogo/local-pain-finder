# {{TARGET_AREA}} Pain Finder — Project Rules

> Project-specific rules. For the underlying methodology, see the `local-pain-finder` skill (cloned to `~/.claude/skills/local-pain-finder/`).

## 1. Project background

- **Project name:** {{TARGET_AREA}} Pain Finder
- **Project type:** Internal tool / workflow engine (NOT a user-facing product)
- **Mission:** Continuously collect, aggregate, and validate local pain points from {{TARGET_AREA}} across multiple channels, producing a verified Top-N list as input to {{OWNER_NAME}}'s product idea pool ({{DOWNSTREAM_CONSUMER}}).
- **Owner:** {{OWNER_NAME}}
- **Existing local assets:** {{EXISTING_ASSETS}}
- **Tech stack:** Markdown-only workflow (human + Claude Code, no scripts, no UI, no database)
- **Downstream consumer:** {{DOWNSTREAM_CONSUMER}}

## 2. Directory layout

```
docs/                  Long-term project docs
├── PRODUCT_SCOPE.md   Long-term boundaries (incl. the 2 hard thresholds)
├── GOLDEN_PRINCIPLES.md  Non-negotiable rules
├── CHANNELS.md        Channel inventory + per-channel strategy
├── decisions/         ADR — long-term decisions
├── research/          RES — research reports (the main output)
└── incidents/         INC — collection failures / data pollution events

milestones/            Milestone files
plans/active/          In-progress Tasks
plans/completed/       Done Tasks (archived)
data/raw/              Per-channel raw collected text (anonymized, immutable)
data/processed/        Themes / scored / graded outputs
WORKING_MEMO.txt       Day-to-day working notes
```

## 3. Required reading order (for new sessions)

1. `AGENTS.md` (this file)
2. `docs/PRODUCT_SCOPE.md`
3. `docs/GOLDEN_PRINCIPLES.md`
4. `docs/CHANNELS.md`
5. `PRD.md`
6. Current milestone in `milestones/`
7. Active task(s) in `plans/active/`
8. `WORKING_MEMO.txt`

## 4. Project-specific discipline

### Truth rule

Every pain entry must include:
- Original source link (URL / file path / interview record path)
- Collection timestamp
- Verbatim source quote (NOT AI-rewritten)
- Channel identifier

If the original is unclear, mark `[ambiguous]`. Never fill in what the user "must have meant."

### Anonymization rule

Any content from public channels (forums, social media, comment sections) must be anonymized before archiving:
- Usernames → `<channel>_user_NNN` (e.g., `forum_user_001`, `fb_user_007`)
- Same user in same channel keeps the same number for cross-analysis
- Phone, email, address removed
- Third-party real names (non-public-figures) → `[local resident X]`
- Screenshot archives: redact usernames + avatars

For merchant interviews: do NOT publish merchant names without their explicit consent. Use `Merchant A (industry: X)` format.

### Scoring transparency rule

Every pain score must include all 4 dimensions, each with a one-line citation that traces to `data/raw/`. Banned: "I feel this is 8."

### Scope boundary

Currently covering **{{TARGET_AREA}}**. Architecture allows future expansion to other areas, but **do not predict-expand** — only consider expansion after 3 stable cycles in {{TARGET_AREA}}.

### Downstream consumer rule

This project's output flows ONLY into `{{DOWNSTREAM_CONSUMER}}`. **Do NOT modify other projects' files.** If a pain points to an existing project that could be improved, write it in the RES report and let {{OWNER_NAME}} decide whether to forward.

## 5. Work cycle (per Task)

Every Task follows this lifecycle: `draft → ready → running → blocked → review → merged → archived`

When blocked, classify the blocker as one of:
- `missing_rule` — no rule covers this; need ADR or RES
- `missing_capability` — tool/access/data unavailable
- `bad_scope` — Task definition is wrong; need to re-split
- `real_bug` — actual error in the code/data/process

## 6. Mechanism file routing

- New fact, but rule unstable → `docs/research/RES-NNNN-<short>.md`
- Long-term system rule changed → `docs/decisions/ADR-NNNN-<short>.md`
- Collection failure / data pollution → `docs/incidents/INC-YYYYMMDD-<short>.md`

## 7. Hard rules (non-negotiable)

- **No edits without owner approval.** When in doubt, ask {{OWNER_NAME}} first.
- **No predicted expansion.** Stick to {{TARGET_AREA}} until 3 stable cycles.
- **No cross-project writes.** Output only to {{DOWNSTREAM_CONSUMER}}.
- **No AI-invented pains.** All pains traced to source evidence.
- **No score without justification.** Each axis cites its source data.
