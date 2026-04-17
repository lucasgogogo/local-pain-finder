# TASK-cycle-02-offline-sweep

> **Template note:** Cycle Task 2 of 5. Copy to `plans/active/TASK-002-offline-channels-sweep.md` and replace placeholders. Owned by {{OWNER_NAME}} — agent assists with anonymization + archive structure but cannot run the channels.

## Metadata
- status: `draft`
- owner: human ({{OWNER_NAME}})
- parent_milestone: milestones/Mx-{{TARGET_AREA}}-{{CYCLE_PERIOD}}-sweep.md
- created_at: {{TODAY}}
- last_updated_at: {{TODAY}}
- priority: P1
- depends_on:
  - none (can run in parallel with TASK-001)

## Goal

{{OWNER_NAME}} runs the cycle's offline / semi-private channels — Facebook local groups + friend interviews + merchant interviews — and produces one anonymized archive per channel for downstream theme aggregation.

## Non-goals
- No theme aggregation (TASK-003)
- No scoring (TASK-003)
- No RES report (TASK-004)
- No online channel collection (TASK-001, agent-owned)
- **No leading questions in interviews** — open-ended, listen, don't sell. Steering invalidates the data.

## Context

Offline / semi-private channels are typically the highest-quality signal:
- Friend interviews are face-to-face — people don't perform politeness like they do online
- One merchant interview ≈ 10 consumer interviews — merchants articulate pains clearly because pain is their daily work
- Local Facebook groups reach people who don't use Reddit or forums (often the older / less tech-forward demographic)

But these channels are inaccessible to the agent: Facebook groups require membership; interviews require a real human in the room or on the phone. So this Task is owner-led.

The agent's role is downstream: receive {{OWNER_NAME}}'s raw notes, help anonymize, propose theme buckets in TASK-003.

## Inputs
- `docs/CHANNELS.md` (CH-009 / CH-010 / CH-011 strategies + interview question templates)
- `docs/GOLDEN_PRINCIPLES.md` (anonymization rules)
- {{OWNER_NAME}}'s list of joined / target Facebook local groups
- {{OWNER_NAME}}'s list of 5–10 friends / neighbors to interview
- {{OWNER_NAME}}'s list of 3–5 local merchants (prefer existing relationships)

## Outputs

```
data/raw/facebook/{{CYCLE_PERIOD}}-<group-slug>.md   (one per group)
data/raw/interviews_friends/{{CYCLE_PERIOD}}.md
data/raw/interviews_merchants/{{CYCLE_PERIOD}}.md
```

### Facebook group archive fields (CH-009)

Main path — active question post:
- Group code (anonymized: `fb_group_A`, `fb_group_B`)
- Question post URL or screenshot path
- Posted timestamp + reply-window-close timestamp
- Reply list — each row: `fb_user_NNN`, original quote, pain candidate flag
- Total reactions / comments
- Notes

Supplementary path — past 3 months of high-engagement threads:
- Same fields, plus thread URL / screenshot

### Friend interview archive fields (CH-010)
- Respondent code (Friend A / B / C ...)
- Date + setting (dinner / phone / coffee shop)
- Duration (minutes)
- Open question used (verbatim)
- Original answer (verbatim, no rewording)
- Probe questions + answers (frequency / severity / current workaround / cost in time/money)
- Pain candidate flag (one line)

### Merchant interview archive fields (CH-011)
- Merchant code (Merchant X, industry = food / retail / service / other)
- Date + channel (in-person / phone / chat)
- Duration
- Two core questions used (verbatim)
- Original answers (verbatim)
- Probe answers
- Pain candidate flag
- Public-name consent? (default: no)

## Invariants

- **Truthfulness:** record verbatim; if {{OWNER_NAME}} adds context, mark `[Owner note]`
- **Anonymization:** Friend names → "Friend A/B/C"; merchant names → "Merchant X (industry: Y)" unless explicit consent
- **No leading:** open-ended question → listen → probe. No selling, no candidate-idea injection
- **Minimum sample:** ≥ 3 friend interviews + ≥ 2 merchant interviews + ≥ 1 Facebook group fully covered. Below this = not complete
- **Screenshots:** redact usernames + avatars before saving

## Planned File Changes

New (no existing files modified):
- `data/raw/facebook/{{CYCLE_PERIOD}}-<group>.md`
- `data/raw/interviews_friends/{{CYCLE_PERIOD}}.md`
- `data/raw/interviews_merchants/{{CYCLE_PERIOD}}.md`
- `data/raw/facebook/screenshots/` (as needed)

## Eval / Test Commands

```bash
ls data/raw/facebook/{{CYCLE_PERIOD}}-*.md
ls data/raw/interviews_friends/{{CYCLE_PERIOD}}.md
ls data/raw/interviews_merchants/{{CYCLE_PERIOD}}.md
```

## Acceptance

- ≥ 3 friend interview records archived
- ≥ 2 merchant interview records archived
- ≥ 1 Facebook group fully covered (question post replies OR 3 months of high-engagement threads)
- All anonymization rules applied (friend names / merchant names / FB usernames)
- Each interview record contains all required fields including verbatim answer + probe + pain flag

## Progress Log
- {{TODAY}} draft created

## Blockers
- blocker_type: none
- description: none
- impact: none
- next_action: {{OWNER_NAME}} schedules interviews

## Decisions Made In-Task
(Filled during execution.)

## Eval Results
(Filled at close-out.)

## Evidence / Artifacts
(Filled at close-out.)

## Follow-up Tasks
- TASK-003-aggregate-and-score (depends on this + TASK-001)

## Completion Summary
(Filled at close-out.)

---

## Appendix — Interview script suggestions

### Friend interview (~ 15-20 min)

**Opening (1 min):**
"I'm working on a small new project and trying to understand what's actually going on for people in {{TARGET_AREA}}. Can I ask you a few questions? No right answers — just whatever's true for you."

**Core question (≥ 5 min):**
"In the last year, what's something in {{TARGET_AREA}} you've found yourself complaining about? Big or small — daily inconveniences, things you can't find, things you've tried to get done and couldn't."

**Probes (2-3 min per pain):**
- How often does this come up?
- How much does it actually affect you?
- What do you do about it now?
- How much time / money does this cost you?
- Have you heard others complain about the same thing?

**Closing:**
"Anything else? Even tiny things count."

---

### Merchant interview (~ 10-15 min)

**Opening:**
"You might remember me — {{EXISTING_ASSETS}}. I'm trying to map out what local merchants in {{TARGET_AREA}} have in common as pain points. Could I ask you a few quick questions?"

**Core question 1 (5 min):**
"What's the most frustrating thing about running your business right now? Marketing, staff, rent, inventory, customer issues, dealing with government — anything."

**Core question 2 (5 min):**
"As a local merchant, what's something {{TARGET_AREA}} as a city needs but nobody's done well?"

**Probes:**
- Do you talk to other merchants? Do they feel the same way?
- If someone could fix this for you, what would you pay per month?
- What have you tried? Why didn't it work?
