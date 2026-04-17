# {{TARGET_AREA}} Pain Finder — PRD

> Defines the current cycle's workflow. Long-term boundaries in `docs/PRODUCT_SCOPE.md`. This file evolves each cycle.

---

## 1. Current stage

**Stage:** MVP validation — first complete scan cycle still in progress. Workflow may adjust.

**Current cycle:** {{CYCLE_PERIOD}}

---

## 2. Core workflow

```
┌─────────────────────────────────────────────────────────┐
│  Scan cycle — one complete cycle per quarter             │
└─────────────────────────────────────────────────────────┘

Step 1: Channel inventory check
  → Read docs/CHANNELS.md, confirm active channels for this cycle
  → If new channel added / old one deprecated, update CHANNELS.md first

Step 2: Raw data collection (agent + human split)
  → Agent runs online channels → data/raw/<channel>/<cycle>.md
  → Human runs offline channels → data/raw/<channel>/<cycle>.md
  → All content anonymized before archiving (see GOLDEN_PRINCIPLES #2)

Step 3: Theme grouping
  → Group all raw signals by theme (transport / food / civic / parenting / pets / classifieds / local services / etc.)
  → Output to data/processed/<cycle>-themes.md
  → Each pain keeps source link / file path

Step 4: Double hard threshold filter
  → Filter 1: AI-buildable (0/1 gate)
  → Filter 2: Product reality (≥3 of 4 dimensions)
  → Pains failing either gate go to "eliminated candidates" with reason
  → Survivors go to scoring

Step 5: 4-axis scoring
  → frequency × impact × AI feasibility × product reality
  → Output to data/processed/<cycle>-scored.md
  → Each axis has a one-line citation

Step 6: Signal grading
  → ≥3 channels = strong / 2 = medium / 1 high-frequency = weak / 1 single = unverified
  → Output to data/processed/<cycle>-graded.md (sorted by score)

Step 7: RES report
  → Write a complete RES: docs/research/RES-NNNN-<short>-<cycle>.md
  → Include: cycle / channels / methods / findings / Top-N + scores + signals + evidence links

Step 8: Feed downstream
  → Append Top-N strong-signal high-score pains to {{DOWNSTREAM_CONSUMER}}
  → Each entry backlinks the RES, lets {{OWNER_NAME}} decide whether to advance to creation
```

---

## 3. Active channels this cycle

See `docs/CHANNELS.md` for full inventory. Summary:

| Type | Count | Collector |
|------|-------|-----------|
| Online public | <fill in> | agent |
| Semi-private | <fill in> | human |
| Offline interviews | <fill in> | human |

---

## 4. What this cycle does NOT do

See `docs/PRODUCT_SCOPE.md` "v1 not in scope." Highlights:

- Automated scraping scripts
- Web dashboard / UI
- Coverage outside {{TARGET_AREA}}
- Large-sample quantitative research
- Direct product creation based on pains (downstream concern)

---

## 5. Downstream consumer protocol

This project's output flows only to:

| File | Write mode | Purpose |
|------|-----------|---------|
| `{{DOWNSTREAM_CONSUMER}}` | Append-only (no deletes) | Idea pool augmentation |
| `docs/research/RES-*.md` | New file per cycle | Full report archive |

**NEVER** modify other projects' files (see GOLDEN_PRINCIPLES #5).

---

## 6. Evolution path (long-term, reference only)

> Vision only, not a commitment. Any evolution requires {{OWNER_NAME}}'s explicit approval.

- **v2 (after 3 stable cycles in {{TARGET_AREA}})**: Consider Python scripts to automate the most repetitive channels.
- **v3 (after v2 stable)**: Consider expanding to other areas.
- **Permanently NOT doing:** see `docs/PRODUCT_SCOPE.md`

---

## Change log

- {{TODAY}} — Created PRD v1, defined first-cycle workflow ({{CYCLE_PERIOD}})
