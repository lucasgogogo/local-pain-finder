# Example — City X first cycle

This folder shows what one complete cycle of `local-pain-finder` produces. It is anonymized from a real run in a ~50,000-population prairie city ("City X" stands in for the actual location). All usernames, business names, and identifying details have been generalized.

Use this as a reference for:
- What a filled-in `AGENTS.md` and `CHANNELS.md` look like after bootstrap
- What the graded pain output (`data/processed/`) looks like after the double hard threshold filter
- What a final RES report looks like

**This is not a real RES** — the City X data here has been stripped down to 1 sample pain to keep the example short. A real cycle typically processes 30–50 raw pain candidates and filters to 1–3 that survive both hard thresholds.

## Files

```
city-x-sample/
├── README.md                                    (this file)
├── AGENTS.md                                    (project rules, placeholders filled)
├── CHANNELS.md                                  (channels filled in for City X)
├── data/processed/2026-Q2-graded-sample.md      (graded pain output sample)
└── docs/research/RES-0001-cityx-sample.md       (sample RES report)
```

## What City X represents

- ~50,000 population
- Small but active local subreddit
- One dominant local community website (forum + classifieds + jobs combined)
- Limited Google Maps coverage (most reviews are short, few low-star)
- Owner has an existing local web property and an established Facebook group reach

This is a typical small-city profile. If your target area is similar in shape, this example shows roughly what to expect. If your area is much larger (>500k) or much smaller (<10k), the channel mix and signal density will look different.

## Lessons from City X cycle 1 (worth knowing before your own first cycle)

1. **Most online channels blocked agent access.** Reddit, the local newspaper, Google Maps, and Google Trends all rejected the agent's user-agent or required JS rendering it couldn't handle. Out of 8 planned online channels, only 2 produced usable data.
2. **One high-quality channel saved the cycle.** The local community website turned out to have enough density (60+ usable records across discussions, classifieds, and jobs) to drive the entire cycle on its own.
3. **The double hard threshold is brutal — and that's the point.** City X cycle 1 surfaced 7 plausible pain themes. After applying the AI-buildable + Product Reality filters, only 1 survived. This is the engine working correctly. A small city's pain mix is mostly infrastructure, public services, or supply-chain — none of which a solo AI-builder can address.
4. **Friend + merchant interviews are where weak signals graduate to strong.** The single survivor (`T-001 Local services match`) was only graded "weak signal" after cycle 1 because online evidence sat in a single channel. Cycle 2 added 3 friend interviews + 2 merchant interviews and that's what moved it to "medium" — and that's what made it worth proposing as a candidate downstream.
