# The Double Hard Threshold — what cuts pains before scoring

> The double threshold is the single most important filter in this methodology. It exists because the failure mode of indie product development is "I built something the user technically wants but the product can't survive."

## Why two thresholds, not one

The first version of this methodology used only one threshold: "AI-buildable." But running a real cycle revealed a blind spot: lots of pains pass the AI-buildable test but the **product itself can't reach users / can't keep them / depends on uncontrollable third parties**.

Examples that passed filter 1 but should have been killed:
- **Anti-fraud detector for fake medical-appointment sites** — AI can absolutely build a directory of known fraud sites. But users don't search for "is this fraud" *before* being defrauded; they search after. The product has no traffic acquisition path.
- **Insurance renewal price-hike alerter** — AI can absolutely scrape and compare. But users renew insurance once a year. They forget the tool exists between uses.
- **"Which clinic has openings today" finder** — AI can absolutely build the UI. But it requires 30+ local clinics to opt in to data sharing. Cold-start is impossible without institutional cooperation.

All three would have made it into a Top-N list under a single filter. All three would waste months of building. Hence the second threshold.

## Hard Threshold 1 — AI-buildable (0/1)

**Test:** Can a single developer using AI-assisted software development tools build the solution end-to-end, without external dependencies on physical, regulatory, or supply infrastructure?

### PASS examples

- Information aggregation / search / matching web app (e.g., local services directory)
- Comparison tool (e.g., insurance rate comparison if the data is publicly accessible)
- Alerting / tracking tool (e.g., policy change tracker)
- Decision-support tool (e.g., decision tree for local services)
- Remote coordination tool (e.g., diaspora-children helping aging-parents-back-home arrange services)

### FAIL examples

- "Town needs a Costco" — requires retail buildout
- "City should fix the street" — requires government action
- "We need more rental housing" — requires construction capital
- "Mobility aids are hard to find" — requires supply chain
- "Local mail service is bad" — requires postal system reform
- "Family doctor wait times are too long" — requires medical staffing

Some pains are partial: "the family doctor problem" can't be solved end-to-end, but "a family-doctor wait-time tracker" might pass filter 1 — then it has to face filter 2 (and likely fails on third-party dependence). Always re-shape the pain to its AI-buildable form before testing.

## Hard Threshold 2 — Product viability (≥3 of 4 dimensions)

For each candidate that passed filter 1, score 0 or 1 on each of these 4 dimensions. **Need at least 3/4 to pass.**

### Dimension 1 — Users can find the tool when they need it

The tool must intersect with the user's natural search/discovery path at the moment of need.

**PASS:** "Find local cleaners" tool — users search Google for "cleaners near me" and your tool can rank.
**FAIL:** "Detect medical-appointment fraud" tool — users don't search for fraud detection; they realize they were defrauded after the fact.
**FAIL:** "Annual insurance renewal alerter" — users don't seek the tool out; you need to push notify, but you have no permission yet.

### Dimension 2 — Value redemption frequency ≥ monthly

How often does the user actually use the tool, on average?

**PASS:** "Find a cleaner" — used every 2-4 weeks for many households.
**PASS:** "Local restaurant freshness check" — used weekly.
**FAIL:** "Insurance renewal compare" — once per year.
**FAIL:** "Specialist wait-time crowdsourcing" — used 1-2x in a multi-year wait.

### Dimension 3 — Cold-start data/supply is publicly accessible OR user-contributed

Where does the data/inventory come from on Day 1, with zero existing users?

**PASS:** Local service matching — public business listings + user reviews.
**PASS:** Local news aggregation — public RSS / scraping.
**FAIL:** Hospital-bed availability — needs hospitals to push data.
**FAIL:** Insurance rate comparison — needs insurers to share or scrape locked APIs.

### Dimension 4 — Low third-party dependence

Does the core feature require ongoing cooperation from medical institutions, government agencies, or large corporations?

**PASS:** A directory of local handymen — depends on handymen wanting visibility (a fragmented, motivated supply side).
**FAIL:** A "real-time clinic openings" tool — depends on clinics opting in.
**FAIL:** Insurance comparison from major carriers — depends on carriers tolerating it.

## How to apply the thresholds in practice

### Step 1: List all themes/pains from your raw data

You'll typically have 20-50 raw pains after a first cycle's online + offline sweep.

### Step 2: For each, ask "what's the AI-buildable shape?"

A pain like "rental housing is impossible to find" might fail filter 1 if interpreted as "build more housing." But asking "what's the AI-buildable shape?" might surface "a real-time scraper of all rental listings across the 4 sites people check" — which DOES pass filter 1.

Be charitable when reshaping, but honest. Don't invent shapes that don't address the actual user pain.

### Step 3: Apply filter 1, eliminate failures with one-line reason

Move them to a "filter-1 eliminated" section with: "Pain X — fails because requires {physical / regulatory / supply / licensing / operational}."

### Step 4: For survivors, score filter 2 (4 dimensions)

For each dimension, write 0 or 1 plus a one-line justification. If 3+ dimensions are 1, the pain passes.

### Step 5: For filter-2 failures, decide eliminated-permanently or shelved

Some failures are **permanent**: e.g., the medical-fraud detector's "users can't find it before being defrauded" is structural, not solvable.

Others are **shelved-for-now**: e.g., "needs 30 clinics to opt in" might become viable once you have a different product with traction in that user base.

Mark each accordingly. Don't re-litigate permanently-eliminated pains in future cycles.

## Realistic outcome distribution

In a typical first cycle:

| Stage | Typical count | Cumulative kept |
|-------|---------------|-----------------|
| Raw pains collected | 30-50 | 30-50 |
| After filter 1 (AI-buildable) | 12-25 | ~50% |
| After filter 2 (product-viable ≥3/4) | 1-5 | ~10-15% |

A cycle that produces 1-3 survivors is **normal and good**. A cycle that produces 10+ "winners" is a sign you're not applying the thresholds honestly. Re-check.

## Why this matters for an indie founder

You have, at most, ~4 product attempts in your career before fatigue / opportunity cost catches up. Each attempt that flames out costs 6-18 months. The two thresholds exist to make sure each attempt is fundamentally viable, not "an idea that sounds good in conversation."

The thresholds are conservative on purpose. Many real opportunities will be falsely eliminated. That's the cost of optimizing against false positives. **Better to miss 5 real opportunities than to ship 1 dead one.**
