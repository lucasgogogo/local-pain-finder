# Scoring rubric — the 4 dimensions

> Scoring happens AFTER the double hard threshold. Pains that don't pass both filters never get scored.

## The formula

```
total_score = (frequency + impact + AI_feasibility × 3.33 + product_reality × 3.33) / 4
```

The `× 3.33` factors normalize the 0-3 scales to be comparable to the 0-10 scales. Result: total scores fall roughly in 0-10 range.

Round to 1 decimal place.

## Dimension 1 — Frequency (0-10)

**Question:** How many independent sources mention this pain?

| Score | Criterion | Example |
|-------|-----------|---------|
| 0 | Owner intuition only, no source | "I just feel this is true" |
| 2 | 1 channel, 1 mention | A single forum thread |
| 4 | 1 channel, multiple mentions | 3+ threads in same forum |
| 6 | 2 channels, modest counts | Forum + Facebook each have 2-3 threads |
| 8 | 3+ channels, strong counts | Forum + FB + interview confirms |
| 10 | All channels with high counts | Saturating signal across the board |

**Negative evidence counts.** A long-empty "wanted-services" classifieds category, despite a busy forum asking for those services, is strong evidence of a discovery gap. Score it accordingly with a clear justification.

**Citation required.** Example: "Frequency 8 — 6 forum threads in past quarter + 1 classifieds-wanted category empty for 12+ months (negative evidence) + 1 merchant confirmed in interview"

## Dimension 2 — Impact (0-10)

**Question:** How many people × how badly affected?

Two sub-axes: **breadth** (how many people) and **intensity** (how badly each one).

| Score | Breadth × Intensity | Example |
|-------|---------------------|---------|
| 1-2 | Niche × mild | "Some collectors annoyed by lack of niche subforum" |
| 3-4 | Niche × severe OR many × mild | "Disabled folks struggle with mail pickup" OR "everyone slightly annoyed by parking" |
| 5-6 | Mid-size × severe OR broad × moderate | "Senior population struggles with X" or "all car owners pay 20% premium" |
| 7-8 | Broad × severe | "All families needing childcare suffer 6-month waitlists" |
| 9-10 | Universal × severe | "Every adult resident impacted regularly with high cost or risk" |

**Try to estimate concrete numbers.** If your area has 50,000 people and the pain affects "all parents of school-age children," that's roughly 8,000 people. If average cost per incident is $200/year, that's $1.6M/year market shape. These rough estimates ground the score.

**Citation required.** Example: "Impact 8 — affects all residents needing local services (~adult population of area, ~30,000 people). Single bad service hire costs $200-2,000 in money or wasted time."

## Dimension 3 — AI Feasibility (0-3)

**Question:** Can AI-assisted software development build this end-to-end?

| Score | Criterion | Example |
|-------|-----------|---------|
| 0 | Cannot pass filter 1 | "Need to open a physical store" — should not be in scoring at all |
| 1 | Software is supporting role; key dependency is external | "Insurance comparison — depends on getting carrier rate data" |
| 2 | Mostly software + minor offline / human element | "Remote coordination of local services — requires occasional handoff to local fulfillment" |
| 3 | Pure software / information / matching layer | "Local services directory + reviews + booking — fully buildable" |

A score of 0 in this dimension means the candidate failed filter 1; it shouldn't be in the scored list.

**Top-N gate:** AI feasibility must be ≥2 to enter Top-N.

**Citation required.** Example: "AI Feasibility 3 — pure software stack: scraping, NLP for review summarization, simple matching algorithm, web app. No supply-chain, licensing, or institutional dependence."

## Dimension 4 — Product Reality (0-3)

**Question:** How many of the 4 product-viability dimensions does this pain pass?

This score equals the count of dimensions passed in `DOUBLE_HARD_THRESHOLD.md`'s filter 2, capped at 3.

| Score | Meaning |
|-------|---------|
| 0 | Fails 4/4 dimensions — should not be in scoring |
| 1 | Passes only 1/4 — fails filter 2, should not be in scoring |
| 2 | Passes 2/4 — fails filter 2, should not be in scoring |
| 3 | Passes 3 or 4 dimensions — passed filter 2 |

If a pain made it into scoring, this score should always be 3. The formal cap is intentional: dimension 4 is binary-ish (you passed filter 2 or you didn't).

**Top-N gate:** Product Reality must be ≥2 to enter Top-N. Combined with the AI Feasibility gate, **Top-N requires both ≥2.**

**Citation required.** Example: "Product Reality 3 — 4/4 reality dimensions pass: users find via SEO + local site referrals; usage is high-frequency; cold-start data from public listings + user contributions; no third-party dependence beyond service-provider opt-in."

## How to handle ties

When two pains have the same total score (rounded), break ties in this order:

1. Higher signal strength (strong > medium > weak)
2. Higher frequency
3. Higher impact

If still tied, list both at the same rank and explain in the report.

## Worked example

Pain: "Local Service Discovery — MVP cuts at 'find a house cleaner'"

| Dimension | Score | Citation |
|-----------|-------|----------|
| Frequency | 8 | 6+ forum threads in past quarter + classifieds-wanted-services empty for 12+ months (negative evidence) + cross-confirmed by 1 merchant interview |
| Impact | 8 | Affects ~30,000 adult residents (full city). Bad cleaner hire costs $200-2,000. Repeat usage. |
| AI Feasibility | 3 | Pure software: directory + reviews + booking + payment. No licensing, no supply-chain. |
| Product Reality | 3 | All 4 dimensions pass: SEO + existing local site refers users / weekly use frequency / public business listings + user reviews as cold start / supply side is independent providers |

**Total** = (8 + 8 + 3 × 3.33 + 3 × 3.33) / 4 = (8 + 8 + 9.99 + 9.99) / 4 = **8.99 / 4 = 7.0** (rounded to 1 decimal)

Wait — that's wrong. Let me recompute: (8 + 8 + 9.99 + 9.99) / 4 = 35.98 / 4 = 9.0. Hmm, actually let me re-check the formula intent.

**Re-check:** If we want a 0-10 normalized total, and our 4 inputs are each 0-10 after normalization (8, 8, 9.99, 9.99), then **arithmetic mean is the correct aggregator** — total is 9.0 in this example. The original formula `/4` is the mean.

So: **Total = (8 + 8 + 9.99 + 9.99) / 4 = 9.0**.

This is high because all 4 dimensions are near maximum. In practice, most pains have at least one weak dimension (often Frequency or Impact for emerging signals), pulling totals into the 5-7 range.

## Score interpretation

| Total | Meaning |
|-------|---------|
| < 4 | Weak across the board; not worth following |
| 4-6 | One or two strong dimensions; watch in next cycle |
| 6-8 | Solid candidate; strong consideration for Top-N |
| 8-10 | Rare. Strong on all dimensions. Definitely Top-N. |

## What scoring won't do

- Score is not a probability of product success. A 9.0 pain can still produce a failed product.
- Score is not a market size estimate. Use Impact's citation for that.
- Score is not a recommendation to build. The methodology stops at "this pain is worth a deeper look."
