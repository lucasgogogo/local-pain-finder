# City X Pain Finder — Channel Inventory (sample)

> Example showing how to fill in `templates/docs/CHANNELS.md` for a real city. All `<TBD>` placeholders have been replaced with City X's actual channels. Status field reflects the cycle 1 reality: most channels were inaccessible to the agent and got marked BLOCKED.

---

## 1. Active channels (v2 for City X — post cycle-1 update)

### Online public channels

#### CH-001 City X subreddit
- **Status:** BLOCKED (bot detection rejects agent user-agent)
- Type: Online public forum
- URL: `https://reddit.com/r/cityx/`
- Collector: agent (originally) → Pat (cycle 2 onward, manual copy)
- Strategy: past 12 months of posts with score ≥ 5; keyword scan ("why is", "anyone know", "where can I", "complaint", "frustrating", "issue with", "help")
- Storage: `data/raw/cityx_subreddit/<cycle>.md`
- Cycle 1 outcome: empty BLOCKED archive written

#### CH-002 Regional subreddit (province-level)
- **Status:** BLOCKED (same bot detection)
- URL: `https://reddit.com/r/<province>/`
- Strategy: search for "City X" mentions past 12 months
- Storage: `data/raw/regional_subreddit_cityx/<cycle>.md`
- Cycle 1 outcome: empty BLOCKED archive written

#### CH-003 City X local newspaper comment section
- **Status:** BLOCKED (paywall + bot rejection)
- URL: `https://cityx-localpaper.example/`
- Storage: `data/raw/cityx_news_comments/<cycle>.md`
- Cycle 1 outcome: empty BLOCKED archive written

#### CH-004 Regional headline aggregator
- **Status:** active (low signal)
- URL: `https://example-regional-news/`
- Strategy: past quarter's headlines mentioning City X; used as theme cross-validation, not primary source
- Storage: `data/raw/regional_news_headlines/<cycle>.md`
- Cycle 1 outcome: 18 headline records archived; weak supplementary signal only

#### CH-005 Google Maps reviews of City X businesses
- **Status:** BLOCKED (JS-rendered, agent can't capture)
- Storage: `data/raw/google_maps/<cycle>-<industry>.md`
- Cycle 1 outcome: empty BLOCKED archive written

#### CH-006 Search intent (Google Trends + AnswerThePublic)
- **Status:** BLOCKED (rate limits + JS rendering)
- Cycle 1 outcome: empty BLOCKED archive written

#### CH-007 Pat's own search analytics (secondhand-goods website)
- **Status:** BLOCKED (auth not configured for cycle 1; Pat will set up MCP credentials before cycle 2)
- Storage: `data/raw/own_search_analytics/<cycle>.md`

#### CH-008 City X Community website (forum + classifieds + jobs combined)
- **Status:** active — **THE primary channel for City X**
- Type: Local community site
- URL: `https://cityx-community.example/`
- Strategy:
  - Discussion section: top 30 most-active threads, deep-scrape OPs + replies for "asking / complaining / service-related"
  - Classifieds Wanted subcategories: capture all active "Wanted" ads
  - Job opportunities: past 30 listings, categorize by industry
  - Category index: thread counts by category (reflects local interest distribution)
- Storage: `data/raw/cityx_community/<cycle>-discussions.md` + `<cycle>-classifieds-jobs.md`
- Cycle 1 outcome: 60+ records across discussions, classifieds, jobs — drove the entire cycle on its own
- Anonymization: usernames → `community_user_NNN`

### Semi-private / offline channels (Pat collects)

#### CH-009 City X Facebook groups
- **Status:** active (Pat collector required)
- Known groups:
  - "City X Buy and Sell" (~ 8,000 members)
  - "City X Community Chat" (~ 1,500 members; Pat is admin)
- Strategy: open question post each cycle (template in CHANNELS.md Appendix A) + supplementary review of past 3 months high-engagement threads
- Cycle 1 outcome: question post drafted, posted in cycle 2 (cycle 1 only had supplementary thread review of 12 threads)

#### CH-010 Friend / neighbor interviews
- Type: Offline 1v1 semi-structured
- Cycle 1 outcome: 0 (deferred to cycle 2 to align with FB question post timing)
- Cycle 2 plan: ≥ 3 friends, casual setting, single open question

#### CH-011 Local merchant interviews
- Type: B2B 1v1 semi-structured
- Cycle 1 outcome: 0 (same reason as CH-010)
- Cycle 2 plan: 2 merchants from Pat's existing relationships

---

## 2. Cycle 1 channel reality summary

Of 11 planned channels, cycle 1 ran:
- **2 active** (CH-004 weak supplementary, CH-008 primary)
- **6 BLOCKED** (CH-001/002/003/005/006/007)
- **3 deferred** (CH-009/010/011 — moved to cycle 2 for timing reasons)

**Lesson:** A small city's "active channel inventory" often shrinks to 1–2 high-quality sources after first contact with reality. Plan the engine around the assumption that one channel will carry the cycle. If that one channel is a high-density local community site (like CH-008 for City X), the cycle still produces useful signal.

## 3. Cross-channel validation rules

Same as the template — strong (≥3 channels), medium (2 channels), weak (1 channel high-frequency), unverified (1 single mention).

## Change log
- 2026-04-15 — CHANNELS v1 created from skill template, all `<TBD>` filled with City X channels
- 2026-04-17 — CHANNELS v2: 6 channels marked BLOCKED post first-contact, CH-008 elevated to primary, cycle 1 reality recorded
