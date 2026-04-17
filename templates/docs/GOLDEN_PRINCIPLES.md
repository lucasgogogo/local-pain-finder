# {{TARGET_AREA}} Pain Finder — Golden Principles

> Read before starting work each session. Compare against during self-review.
> Modifying these requires {{OWNER_NAME}}'s explicit approval, with a change log entry.

## Principle list

### 1. Every pain must trace to original evidence — no "source-less pains" allowed

- **Why:** This project's only value is data truthfulness. Once an AI-invented or AI-inferred "imaginary pain" enters the list, the downstream consumer ({{OWNER_NAME}}) builds products on false signals, wasting months. One contamination is enough to destroy the engine's value.
- **How to apply:**
  - Every pain entry must include at least one **original evidence link / file path** (forum URL / news article / screenshot path / interview recording filename)
  - Pains based on {{OWNER_NAME}}'s daily intuition with no evidence must be tagged `[hunch, unverified]` to enter `{{DOWNSTREAM_CONSUMER}}`, and CANNOT enter the "verified Top-N" list
  - When AI groups or summarizes, if it wants to "fill in user intent," it must use `[AI interpretation]` tag alongside the original quote — never replacing the original

### 2. Public-channel scrapes must be anonymized before archiving

- **Why:** Forum / Facebook / comment-section users did not consent to being researched. Storing usernames + personal info, if leaked, can result in reports, account bans, or legal risk (privacy laws like PIPEDA in Canada or GDPR in Europe).
- **How to apply:**
  - Usernames replaced with channel identifier + sequence number (e.g., `forum_user_001`, `fb_user_007`); same user in same channel keeps same number for cross-analysis
  - Phone, email, home address, license plates, IDs removed
  - Third-party real names (people other than the post author): public figures (mayor, councilors) preserved; private individuals anonymized as `[local resident X]`
  - Screenshots: redact usernames + avatars before saving
  - Merchant interviews: do NOT publish merchant name without explicit consent — record as "Merchant A (industry: X)"

### 3. Pain scoring must fill all 4 axes with traceable citations

- **Why:** Scoring drives Top-N selection. If "I feel this is 8" becomes acceptable, the entire quantification layer collapses, and downstream decisions are based on unreliable priorities.
- **How to apply:** Every pain must fill 4 axes:
  - **Frequency (0-10):** How many independent sources mention it? Must trace specific counts to `data/raw/`. 1=single source, 5=≥3 channels cross-mentioning, 10=multi-channel high-frequency
  - **Impact (0-10):** How many people × intensity. Must rough-estimate "~X people affected + economic or emotional intensity Y" — banned: "lots of people are annoyed"
  - **AI Feasibility (0-3):** Pure software / aggregation = 3. Mostly software + minor offline = 2. Software + key external dependency = 1. Mostly offline = 0 (don't enter scoring)
  - **Product Reality (0-3):** How many of the 4 reality dimensions pass (see PRODUCT_SCOPE)
  - Each axis cited with one-line justification: "Frequency 7 — forum 4 threads + FB 6 posts + 1 merchant interview"
  - Total = (freq + impact + AI_feasibility × 3.33 + product_reality × 3.33) / 4

### 4. Every cycle must have a clear time window and channel inventory

- **Why:** If "scanning" is vaguely "collecting from a few places over some time," results are non-reproducible and non-comparable. Three months later, no baseline for trend analysis.
- **How to apply:**
  - Every RES report opens with: **Collection cycle** (e.g., {{CYCLE_PERIOD}}) + **Channel inventory** (precise to subforum / group name / interview-target categories and counts)
  - Same channel across cycles must use same collection strategy (keywords, scrape depth, time range) for cross-cycle comparison
  - If a channel was inaccessible / data missing in a cycle, explicitly write "channel X not collected this cycle, reason Y" — NEVER pretend it was collected

### 5. This project's outputs only flow to {{DOWNSTREAM_CONSUMER}}, no cross-project writes

- **Why:** This project is the upstream data producer. If it directly modifies downstream products' files, it breaks downstream version control and decision authority.
- **How to apply:**
  - Allowed write/modify range: this project's own directory + {{DOWNSTREAM_CONSUMER}} (append-only)
  - **DO NOT** modify any other project files on the user's machine
  - If a pain points to "an existing project that could be improved" (e.g., {{OWNER_NAME}}'s users complaining about a feature), open a RES note and let {{OWNER_NAME}} decide whether to forward — this project does NOT take direct action

### 6. AI-supplied "training memory" facts about {{TARGET_AREA}} must be flagged

- **Why:** AI models have limited knowledge of small markets like {{TARGET_AREA}}. Memory-based "local facts" are often wrong (wrong street names, wrong dates, wrong organizations). Such errors in a RES cause downstream mis-judgment.
- **How to apply:**
  - Concrete local facts (place names, history, people, businesses, policies) must be tagged `[needs human verification]` or accompany original-source URL
  - Prefer real-time web scraping or RAG over model memory — pulling from local news / city government / Wikipedia is more reliable than AI memory
  - {{OWNER_NAME}} does final fact-checking; AI does NOT claim "I should know" local knowledge

## Change log

- {{TODAY}} — Created GOLDEN_PRINCIPLES from skill defaults; approved by {{OWNER_NAME}} at project bootstrap
