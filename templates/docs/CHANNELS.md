# {{TARGET_AREA}} Pain Finder — Channel Inventory

> Authoritative source for which channels this project collects from, and how. Modify this file BEFORE adding/changing/deprecating any channel.
> Field definitions at the bottom.

---

## CUSTOMIZE BEFORE FIRST USE

The categories below describe channel **types** that exist in most local markets. The skill scaffolds this template with `<TBD: ...>` placeholders. **You must research and fill in the actual channels for {{TARGET_AREA}}** before starting the first online sweep (Task 01).

Research checklist:
- [ ] Search Reddit for `r/<your-area>` — does it exist? Active?
- [ ] Search "{{TARGET_AREA}} forum" / "{{TARGET_AREA}} community" — find the local-equivalent message board
- [ ] Search "{{TARGET_AREA}} news" — find the main local newspaper/news site
- [ ] Search "{{TARGET_AREA}} classifieds" — find the local classifieds equivalent
- [ ] Search Facebook for "{{TARGET_AREA}} buy and sell" / "{{TARGET_AREA}} community" — list the active groups you can join
- [ ] Inventory your existing local relationships — friends and merchants you might interview

---

## 1. Active channels (v1 for {{TARGET_AREA}})

### Online public channels

#### CH-001 Local subreddit

- **Status:** active / blocked (set during research)
- Type: Online public forum
- URL: `<TBD: e.g., https://reddit.com/r/yourcity/>`
- Collector: agent (WebFetch / WebSearch)
- Strategy:
  - Capture past 12 months of posts with score ≥ 5 OR comments ≥ 3
  - Keyword scan: "why is" / "anyone know" / "where can I" / "complaint" / "frustrating" / "issue with" / "help"
  - Exclude: "moved to" / "looking to move" (relocation queries are not pains)
- Frequency: One full scan per cycle
- Storage: `data/raw/local_subreddit/<cycle>.md`
- Known limits: Small subreddits may have low post volume; supplement with broader regional subreddit searches for `{{TARGET_AREA}}` mentions
- Anonymization: usernames → `reddit_user_NNN`

#### CH-002 Regional subreddit (broader scope)

- **Status:** active / blocked
- Type: Online public forum (search broader region for {{TARGET_AREA}} mentions)
- URL: `<TBD: e.g., https://reddit.com/r/yourstate/>`
- Strategy: Search subreddit for "{{TARGET_AREA}}" mentions in past 12 months; same keyword filters
- Storage: `data/raw/regional_subreddit_local/<cycle>.md`

#### CH-003 Local newspaper comment section

- **Status:** active / blocked
- URL: `<TBD: e.g., https://yourlocalpaper.com/>`
- Strategy: Past 3 months of articles; focus on articles with comments ≥ 5; extract complaints about civic / service issues
- Storage: `data/raw/local_news_comments/<cycle>.md`
- Known limits: paywalls may restrict access

#### CH-004 Local news titles aggregator

- **Status:** active / blocked
- Type: Local news aggregator (some areas have this; some don't)
- URL: `<TBD: optional>`
- Strategy: Headlines from main pages (past quarter), used as theme-validation supplement, NOT primary signal source
- Storage: `data/raw/news_headlines/<cycle>.md`

#### CH-005 Google Maps reviews of local businesses

- **Status:** active / blocked (likely blocked: JS-rendered)
- Strategy: By industry (food / retail / service / civic / medical), capture past 12 months of ≤2 star reviews; focus patterns: "can't find" / "no answer" / "can't book" / "service is bad"
- Storage: `data/raw/google_maps/<cycle>-<industry>.md`

#### CH-006 Search intent (Google Trends + AnswerThePublic)

- **Status:** active / blocked (likely blocked: JS-rendered, rate limits)
- Strategy: Seed term "{{TARGET_AREA}}"; extract related searches / rising searches / question searches (who/what/when/where/why/how)
- Storage: `data/raw/search_intent/<cycle>.md`

#### CH-007 Your search analytics (if you have a local site)

- **Status:** active / N/A
- Available only if {{EXISTING_ASSETS}} includes a local website with Search Console / Plausible / similar
- Strategy: Past 90 days of all queries; filter for question-structured queries ("how to" / "where" / "is there" / "when")
- Storage: `data/raw/own_search_analytics/<cycle>.md`

#### CH-008 Local community/classifieds site (if exists)

- **Status:** active / blocked
- Type: Local community site (forums + classifieds + jobs + business directory)
- URL: `<TBD: e.g., https://yourcitycommunity.com/>`
- Strategy:
  - Discussion section: top 30 most-active threads, deep-scrape OPs + replies for "asking / complaining / service-related"
  - Classifieds Wanted subcategories: capture all active "Wanted" ads (services wanted / merchandise wanted / etc.)
  - Job opportunities: past 30 listings, categorize by industry (reflects local labor shortages)
  - Category index: thread counts by category (reflects local interest distribution)
- Storage: `data/raw/local_community/<cycle>-discussions.md` + `<cycle>-classifieds-jobs.md`
- Anonymization: usernames → `community_user_NNN`
- Why valuable: when present, this is often THE highest-signal local channel — a local community site with high member count + broad post diversity allows strong intra-channel cross-validation

### Semi-private / offline channels (human collector)

#### CH-009 Local Facebook groups

- **Status:** active (human collector required)
- Type: Semi-private community
- Known groups (research before starting):
  - `<TBD: "{{TARGET_AREA}} Buy and Sell">`
  - `<TBD: "{{TARGET_AREA}} Community">`
  - `<TBD: other relevant groups>`
- Collector: {{OWNER_NAME}}
- **Strategy: Active question-post + supplementary thread review**
  - **Main path:** Each cycle, post one open-ended question (template in Appendix A) → wait 7-14 days for replies → archive responses with anonymized IDs
  - **Supplementary:** Review past 3 months of high-engagement posts (replies ≥ 10 / reactions ≥ 20) for "looking for X / recommendations / complaints / questions"
  - **Post wording principles** (review against these BEFORE posting):
    - Open-ended question
    - No leading
    - No selling
    - Wide enough scope
    - Low answer-effort barrier
    - Privacy-aware
- Frequency: 1 question post per cycle + ongoing thread review
- Storage: `data/raw/facebook/<cycle>-<group>.md`
- Anonymization: usernames → `fb_user_NNN`; screenshots redact usernames + avatars

#### CH-010 Friend / neighbor interviews

- Type: Offline 1v1 semi-structured interviews
- Collector: {{OWNER_NAME}}
- Strategy:
  - 5-10 local friends / neighbors / family members, casual meal or chat setting
  - One fixed open question: "What's something you wished worked better in {{TARGET_AREA}} over the last year?"
  - Probe after hearing pain: frequency? severity? current workaround? cost in time/money?
  - No leading, no selling
- Frequency: ongoing through cycle (not concentrated in one week)
- Storage: `data/raw/interviews_friends/<cycle>.md`
- Anonymization: friend names → "Friend A / Friend B"

#### CH-011 Local merchant interviews

- Type: B2B 1v1 semi-structured interviews
- Collector: {{OWNER_NAME}}
- Strategy:
  - Prefer merchants {{OWNER_NAME}} has existing relationship with (already trust-building)
  - 3-5 merchants, phone or in-person
  - Core questions: "What's the most frustrating thing about running your business?" + "What does {{TARGET_AREA}} need that nobody's done well?"
  - One high-quality B2B interview > 10 C-end interviews — merchants articulate pains clearly
- Frequency: 1-2 per cycle
- Storage: `data/raw/interviews_merchants/<cycle>.md`
- Anonymization: do NOT publish merchant names without explicit consent — use "Merchant X (industry: Y)"

---

## 2. Backup / candidate channels (not yet activated)

> Channels worth evaluating later; defer until data shape is clearer.

- Local radio station's online comments / call-in summaries
- City government's published complaint records
- TikTok / Instagram local hashtags
- Local Discord servers (if they exist)
- Local Slack / community workspaces

---

## 3. Cross-channel validation rules

- **Strong signal:** ≥ 3 different channels independently mention the same pain
- **Medium signal:** 2 channels confirm, OR 1 channel high-frequency (≥ 5 mentions)
- **Weak signal:** 1 channel single mention
- **Unverified:** {{OWNER_NAME}} personal observation only, no channel evidence

Cross-channel cross-validation is THE core method for reducing single-channel bias. All RES outputs grade by this scale.

---

## 4. Field definitions

| Field | Meaning |
|-------|---------|
| Type | Channel nature (online public / semi-private / offline) |
| URL | Channel entry point (if applicable) |
| Collector | agent (Claude) / human ({{OWNER_NAME}}) |
| Strategy | Specific what / how / what keywords |
| Frequency | How often to run |
| Storage | Where raw data goes, naming convention |
| Known limits | Channel's inherent sample bias or access barriers |
| Anonymization | Personal info handling rules |

---

## Change log

- {{TODAY}} — Created CHANNELS v1; needs customization with {{TARGET_AREA}}-specific channels before Task 01

---

## Appendix A — Facebook group question post template (CH-009)

> A template that follows the post-wording principles. Adapt to your voice. **Do NOT use verbatim if it doesn't sound like you** — admins reject posts that look templated.

### English

> Hi everyone, I'm {{OWNER_NAME}} — {{EXISTING_ASSETS}}.
>
> I'd like to spend some spare time building **one or two more small local tools or services** for {{TARGET_AREA}}. But instead of guessing what to build, I'd rather hear from you first about what's actually going on day-to-day.
>
> Two quick questions:
>
> 1. **Is there anything in {{TARGET_AREA}} you've been trying to do but can't quite get done?**
> (Something you've been looking for but can't find, something you've tried multiple times that won't stick, or something this town just doesn't have.)
>
> 2. **If someone could help you sort that out, what would actually be most useful to you?**
>
> One sentence is fine. Write as much or as little as you want. **If it's something I can build, I'll build it.**
>
> Not selling anything, not collecting contact info, no business pitch. Thanks everyone!

### Notes

- The implicit commitment "If it's something I can build, I'll build it" is a soft promise — only post if you're prepared to honor it
- Do NOT add specific candidate ideas to the post (biases responses toward those ideas)
- Do NOT promise to "send a report" unless you actually plan to (creates obligation)
- After posting, wait 7-14 days. Some groups have moderation queues — first post may take 2-5 days to appear
- Archive each reply with `fb_user_NNN` anonymization
