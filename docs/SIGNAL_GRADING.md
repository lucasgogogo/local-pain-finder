# Signal grading — how strong is the evidence

> Signal grading is independent of score. A pain can have a high score AND a weak signal — that means "promising, but go validate before committing."

## Why signal matters separately from score

Score measures "if true, how big is it?" Signal measures "how confident are we it's true?"

Most of the failure modes in indie product development come from acting on high-score / low-signal pains. The product gets built; the pain turns out to be smaller or more idiosyncratic than the source suggested. Signal grading forces explicit acknowledgment of this risk.

## The 4 grades

### Strong signal

**Definition:** ≥3 independent channels confirm the same pain.

"Independent" means the channels don't share users or data sources. A subreddit and a Facebook group with 80% overlapping members count as 1 channel. A forum and a paid merchant interview are 2 distinct channels.

**Example:** "Cleaners are hard to find" appears in:
- Local forum (5 threads)
- Local Facebook group (3 posts)
- Merchant interview (1 cleaning company confirms "we get most leads from word-of-mouth, would prefer a platform")

→ 3 distinct channels = strong signal.

### Medium signal

**Definition:** 2 channels confirm.

**Example:** Same pain, but no merchant interview yet. Only forum + Facebook.

→ 2 channels = medium signal.

### Weak signal

**Definition:** 1 channel with high frequency.

"High frequency" = 5+ independent mentions within the same channel.

**Example:** A forum with 6 threads about the same pain over the past 3 months, no other channel confirms.

→ 1 channel × high frequency = weak signal.

### Unverified

**Definition:** 1 channel with single mention, OR owner intuition only.

**Example:** A single forum thread, or the project owner's personal hunch.

→ Unverified.

## Grading rules

### Cross-channel doesn't mean cross-mention

If 5 forum threads all link back to the same Facebook post, that's still 1 source (the Facebook post).

### Negative evidence counts as a channel

If your forum has weekly "looking for X" threads AND your local classifieds-wanted-X category has been empty for 12 months, the empty classifieds is independent corroborating evidence. Count it as a channel.

### Owner intuition never counts as a channel

Project-owner gut feelings are valuable for prioritizing investigation, but never count toward signal strength. If your gut says "I think this is real," your job is to find external evidence, not to upgrade the signal.

### Interviews count, but rate the interviewees

A 60-year resident who's a merchant in town counts more than a 6-month newcomer. When citing interview evidence, note the interviewee's relevance ("local cleaning business owner, 8 years in town" vs "friend who recently moved here").

## How signal interacts with score

### Top-N entry rules

A pain enters the Top-N if:
- Total score ≥ threshold (typically 6.0+)
- AI Feasibility ≥ 2
- Product Reality ≥ 2
- Signal strength: **medium or strong**

Weak-signal high-score pains are listed in the RES report as **"promising but unverified"**. They're not Top-N. They become candidates for next cycle's deeper validation.

### What weak-signal pains tell you

A weak-signal high-score pain is a directive: **next cycle, target this pain specifically.**

Example: First cycle finds "cleaners hard to find" with weak signal (1 forum). Owner takes the actionable lesson:
- Next cycle, ask 5 friends specifically: "How did you find your cleaner?"
- Next cycle, interview 2 cleaning service owners: "How do you get clients?"
- These targeted probes either upgrade the signal (medium / strong next cycle) or kill the pain.

### What strong-signal pains tell you

A strong-signal high-score pain is the actionable Top-N. Recommend it for the downstream `IDEAS.md`.

A strong-signal LOW-score pain is real but small. Note it in the RES as "real but limited" — useful context, but not a recommendation.

## Cross-cycle dynamics

Signal can change across cycles. Track:

- **Stable signal**: appears at the same strength every cycle → trust it, this is real
- **Rising signal**: weak in Q1, medium in Q2, strong in Q3 → prioritize, market is forming
- **Falling signal**: strong in Q1, medium in Q2, weak in Q3 → either solved by someone else or was a trend
- **One-cycle signal**: appears once at any strength, then disappears → false alarm or rare event

Cross-cycle tracking is one of the main reasons to run this methodology repeatedly. A single cycle is a snapshot; trends only emerge with repetition.

## Reporting signal in the RES

In the RES report's Findings table, signal is a required column:

| Rank | Pain | Score | Signal | Top-N? |
|------|------|-------|--------|--------|
| 1 | Local Service Discovery | 7.0 | weak (1 channel + negative evidence) | candidate; needs validation |
| 2 | Pain B | 6.5 | strong (forum + FB + interview) | YES |

The signal column carries the doubt. Don't hide it; surface it.

## What signal grading is NOT

- It's not a vote count. 100 mentions in 1 channel ≠ strong signal.
- It's not a quality measure. Strong signal can still be wrong (e.g., 3 channels all repeating a popular myth).
- It's not statistical significance. This is signal aggregation, not statistical research.

## Anti-pattern: signal washing

A common failure: collecting from many channels but only counting confirmatory evidence. If 50 people in your forum say cleaners are hard to find, AND 100 people in the same forum say cleaners are easy, the pain isn't real.

When citing signal, count both confirming and disconfirming mentions. If the ratio is 2:1 confirm:disconfirm, the channel still counts but the citation should note the contention. If it's 1:1 or worse, the channel doesn't count.
