# {{TARGET_AREA}} Pain Finder — Product Scope

## One-line description

This is {{OWNER_NAME}}'s internal pain-discovery engine, continuously collecting local user pain signals from {{TARGET_AREA}} across multiple channels, quantifying / aggregating / validating them, and outputting a verified pain-point list as the upstream supply for future product creation. **It is NOT a user-facing product. No UI, not for public release.**

## Primary user

- **Sole user:** {{OWNER_NAME}} (project owner / developer)
- **Downstream consumer:** {{DOWNSTREAM_CONSUMER}} (idea pool)
- **Indirect serving:** Future products created based on this idea pool

## Product thesis (long-term value)

> What's true here regardless of how the world changes:

- **Pain ≠ business opportunity, but business opportunity always begins with real pain.** A developer who doesn't know their users' real pains is gambling with every product.
- **5K-200K-population markets can't do traditional user research, but they can do "signal aggregation + persistent observation."** Single-channel evidence is insufficient; multi-channel cross-validation is the methodology that works for small markets.
- **Data truthfulness is this project's only value.** Once a pain is AI-invented or sample-biased, the entire engine's value goes to zero.

## Core JTBD (Jobs To Be Done)

> What {{OWNER_NAME}} "hires" this project to do, in priority order:

1. **Continuously generate verified Top-N pain lists for {{TARGET_AREA}}**, so {{OWNER_NAME}} doesn't have to invent ideas from thin air
2. **Sediment collection channels and methodology**, so each cycle's cost decreases and quality increases
3. **Preserve original evidence dossiers**, so any pain can be traced to source — preventing "AI hallucination pains"

## Product layer boundaries

- **Collection layer (signal sources):** Local subreddit / news site / classifieds / forum / Google Maps / Trends / search analytics / Facebook groups / friend interviews / merchant interviews. Each channel has its own raw data archive in `data/raw/`.
- **Processing layer (aggregation + quantification):** {{OWNER_NAME}} + Claude collaborate on theme grouping, frequency counting, impact scoring, AI feasibility assessment, product reality assessment. Output to `data/processed/`.
- **Output layer (artifacts):** Each cycle produces one RES report (`docs/research/`), and Top-N pains get written to `{{DOWNSTREAM_CONSUMER}}`.

## Explicit product positions

> The product's stance on truthfulness, uncertainty, and what it must NOT imply.

- **Truth boundary:** Every pain must trace to original evidence (URL / screenshot / interview file). Pains based on intuition without evidence must be marked `[hunch, unverified]` and CANNOT enter the official list.
- **Uncertainty rule:** Pain scores (frequency × impact × AI feasibility × product reality) must show citation for each axis. "I feel this is 8" is BANNED — must write "based on forum 12 + FB 5 + 2 merchant interviews, ~X people affected."
- **Must NOT imply:**
  - Cannot let any downstream consumer mistake these pains for "validated by deep user research" — this project does signal aggregation, NOT large-sample quantitative research
  - Cannot let `{{DOWNSTREAM_CONSUMER}}` ideas appear "market-confirmed" — they are only "signaled, worth further validation"

---

## Output filter HARD CONSTRAINT 1 — AI-buildable (project's highest priority)

> The final outputs (per-cycle RES Top-N + writes to `{{DOWNSTREAM_CONSUMER}}`) MUST satisfy this hard constraint. No matter how high the score, candidates failing this gate do NOT enter Top-N and do NOT get written to the idea pool.

**Hard constraint:** Pain candidates output by this project must be solvable by **AI-assisted independent software development (web app / mobile app / web tool)**.

**Why:**
- {{OWNER_NAME}}'s execution capability is "AI-assisted software development" — no physical builds, no government relations, no supply chain, no licensed services
- Finding a painful pain that {{OWNER_NAME}} can't solve with their only execution capability (AI-assisted software) just means "knowing the pain exists" — not a business opportunity
- Therefore "AI feasibility" is NOT one of the scoring dimensions, it's a **prerequisite filter gate** — failing pains never even enter scoring

**PASS examples:**
- Information aggregation / matching / search (e.g., local services matching web app)
- Information validation / fraud detection (e.g., fraudulent-site identification tool)
- Data tracking / alerting (e.g., local ISP price-hike alerter)
- Automated workflow (e.g., smart Q&A + form-filling assistant)
- Comparison / decision support (e.g., local insurance comparison tool)
- Remote coordination (e.g., diaspora-children-helping-aging-parents tool)

**FAIL examples:**
- "Town needs a Costco" (requires retail acquisition)
- "City should fix the road" (requires government action)
- "Local rental supply gap" (requires real estate investment)
- "Mobility aid supply" (requires supply chain)
- "Local mail service is bad" (requires postal infrastructure)
- "Family doctor wait times" (requires medical licensing)

**Relationship to scoring:**
- This is a 0/1 gate (pass/fail), not a score
- After passing the gate, "AI feasibility" then gets a 0-3 sub-score as a scoring dimension (see `docs/SCORING.md` in the skill repo)

---

## Output filter HARD CONSTRAINT 2 — Product viability

> **Background:** Hard constraint 1 only addresses "can AI write the code?" — it doesn't address "can users find the tool, will value redemption sustain, and is third-party dependence acceptable?"
>
> This second hard constraint covers the "AI can build it ≠ product can survive" judgment blind spot.

**Hard constraint:** Pain candidates output by this project must satisfy **at least 3 of the 4** product viability dimensions, otherwise NO Top-N entry.

1. **Users can find the tool** — Target users can think of / find the tool when the need arises (NOT a dead-loop like "anti-fraud tool that users only check after being defrauded")
2. **Value redemption frequency reasonable** — Users have at least monthly or quarterly use occasions (NOT "use once a year" low-stickiness tools)
3. **Cold-start data/supply controllable** — Cold-start data comes from AI-accessible public sources / {{OWNER_NAME}}'s existing assets / user contributions, NOT requiring third-party batch cooperation
4. **Low third-party dependence** — Core function does NOT require ongoing cooperation from medical institutions / government / large corporations (insurance carriers, ISPs)

**PASS examples:**
- Local services matching (high-frequency, public-data cold start, no third-party dependence)
- Local news aggregation (daily browsing, public scraping, no third-party gates)

**FAIL examples:**
- Anti-fraud detection (fails dim 1 — users don't search before being defrauded)
- Insurance renewal price-hike alerter (fails dim 2 — once-a-year usage)
- "Clinic openings today" finder (fails dim 4 — needs 30 clinics to opt in)
- ISP price comparison (fails dims 3 + 4 — carriers don't publish data)

**Relationship to scoring:**
- ≥3 of 4 satisfied = pass gate
- After passing, "Product Reality" gets a 0-3 score as a scoring dimension (each satisfied dim = +1, capped at 3)
- **Top-N gate:** AI Feasibility ≥ 2 + Product Reality ≥ 2

---

## v1 in scope

- Pain collection within {{TARGET_AREA}} (online channels + semi-private + offline interviews)
- Theme grouping + 4-axis quantitative scoring
- One full scan per cycle (typically quarterly)
- Top-N candidates appended to `{{DOWNSTREAM_CONSUMER}}`
- Pure markdown workflow (human + Claude manual), no code, no automation

## v1 explicitly NOT included (Out of Scope)

> Why "not in v1" — to prevent future scope creep.

- **Automated scraping scripts** — Not in v1. Reason: still iterating methodology; premature automation locks in wrong processes. Reconsider after 2-3 stable cycles.
- **Web dashboard / UI** — Not in v1. Reason: sole user is {{OWNER_NAME}}; markdown + Claude is enough. Building a UI is over-engineering.
- **Coverage outside {{TARGET_AREA}}** — Not in v1. Reason: {{TARGET_AREA}} data isn't stable yet; premature expansion dilutes effort. Architecture allows future expansion, but only after {{TARGET_AREA}} stabilizes for 3 cycles.
- **Large-sample quantitative research** — Not in v1. Reason: small markets have insufficient samples for statistical significance. This project does signal aggregation, NOT statistical research.
- **Public release of pain reports** — Not in v1. Reason: this is an internal tool; public release introduces social pressure that biases collection.
- **Direct product creation from pains** — NOT in this project at all. Reason: project creation is a downstream process; this project only outputs "candidate signals," it does NOT decide whether to build.

## User-facing answer contract

> The "user" is {{OWNER_NAME}}. All RES outputs to {{OWNER_NAME}} must include:

- **Subject:** Which pain or pain group (NOT vague "transportation issue" — concrete like "{{TARGET_AREA}} winter bus schedule causes elderly mobility difficulty")
- **Time / scope:** Collection cycle (e.g., {{CYCLE_PERIOD}}, date range) + covered channel list
- **Conclusion or uncertainty:** Each pain marked `[strong signal]` `[medium signal]` `[weak signal]` `[unverified]`
- **Source / evidence:** Original URL / screenshot path / interview record path; at least 1 per pain

## Change log

- {{TODAY}} — Project created. Coverage: {{TARGET_AREA}}. Form: pure markdown workflow. Both hard constraints adopted from skill defaults.
