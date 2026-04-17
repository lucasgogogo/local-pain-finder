# How to bootstrap a new project

> Step-by-step walkthrough for spinning up your first pain-discovery project. Total time: 30 minutes setup + 2-4 weeks for the first full cycle.

## Prerequisites

- Claude Code installed
- A target geographic area in mind (a single city, town, or community of 5K-200K people)
- A directory where the project will live (e.g., `~/projects/<your-area>-pain-finder/`)
- A "downstream consumer" in mind — the file or directory where pain candidates will eventually be written. This can be:
  - A simple `IDEAS.md` you keep elsewhere
  - A Notion / Linear / Trello board (you'll write the pains as markdown then paste manually)
  - A team's idea-pool repo

## Option A — Use the skill in Claude Code

1. **Install the skill:**

   ```bash
   git clone https://github.com/<your-username>/local-pain-finder.git ~/.claude/skills/local-pain-finder
   ```

2. **Invoke the skill:**

   In Claude Code, type:

   ```
   /local-pain-finder
   ```

3. **Answer the bootstrap questions** (Claude will ask one at a time):

   - "What's your target area?" → e.g., "Smallville, Kansas"
   - "What's your name (used in templates as the owner)?" → e.g., "Sam"
   - "Do you have any existing local assets?" → e.g., "Yes, I run smallvillehockey.com" or "No"
   - "Where should pain candidates eventually be written?" → e.g., "../my-ideas/IDEAS.md"
   - "Where should this project be created?" → e.g., "~/projects/smallville-pain-finder"

4. **Wait for scaffolding** — Claude creates the directory, copies templates, replaces placeholders.

5. **Read the bootstrapped files in order** (Claude will tell you which):
   - `AGENTS.md` — project rules
   - `docs/PRODUCT_SCOPE.md` — long-term boundaries (incl. the 2 hard thresholds)
   - `docs/GOLDEN_PRINCIPLES.md` — non-negotiable rules
   - `docs/CHANNELS.md` — channel inventory (you'll customize this)
   - `PRD.md` — current cycle workflow

6. **Customize `docs/CHANNELS.md`** for your specific area. The template lists channel categories (local subreddit, local forum, local FB groups, etc.) but doesn't know your specific area's channels. You'll need to research:
   - What's the local subreddit for your area? (search reddit.com for your city name)
   - What's the local forum / community site? (search "<your city> forum" or "<your city> community")
   - What's the local newspaper? (search "<your city> news")
   - What local Facebook groups exist? (search Facebook for your city + "buy and sell" / "community" / "general")
   - Replace `<TBD: your local subreddit URL>` etc. throughout `docs/CHANNELS.md` with real values.

7. **Start Task 01** (online channel sweep). The Task file is already in `plans/active/`.

## Option B — Manual setup (no Claude Code)

If you don't have Claude Code or prefer manual work:

1. Clone or download the repo to your machine
2. Copy `templates/` to your project directory:

   ```bash
   cp -r templates/* ~/projects/<your-area>-pain-finder/
   ```

3. Manually replace placeholders in every `.md` file:
   - `{{TARGET_AREA}}` → your area name
   - `{{OWNER_NAME}}` → your name
   - `{{EXISTING_ASSETS}}` → your existing local presence (or "none")
   - `{{DOWNSTREAM_CONSUMER}}` → path to your idea pool
   - `{{CYCLE_PERIOD}}` → e.g., `2026-Q3`
   - `{{TODAY}}` → today's date in YYYY-MM-DD

4. Create empty subdirectories:

   ```bash
   mkdir -p data/raw data/processed docs/decisions docs/research docs/incidents plans/completed
   ```

5. Move cycle Task files into `plans/active/`:

   ```bash
   mv templates/plans/TASK-cycle-*.md plans/active/
   ```

6. Read everything, customize `docs/CHANNELS.md`, start Task 01.

## What the first cycle looks like (timeline)

### Week 1 — Online sweep (Task 01)

Day 1-2: Customize `docs/CHANNELS.md` with your area's specific channels.

Day 3-7: Run the online sweep. Visit each channel, capture pain-relevant posts/threads/comments into `data/raw/<channel>/<cycle>.md`. Anonymize as you go (replace usernames with `<channel>_user_NNN`).

Expect 20-50 raw pains.

### Week 2 — Offline channel kickoff (Task 02 part 1)

Day 1: Write a Facebook group post asking the open-ended question (template in `templates/docs/CHANNELS.md` Appendix A). Post it. Wait for responses.

Day 2-7: Schedule 5-10 friend interviews. Schedule 3-5 merchant interviews. These take 1-3 weeks to complete due to scheduling realities.

### Week 3-4 — Interviews + provisional v0.1 (Task 02 + Task 03 v0.1)

Conduct interviews. Capture into `data/raw/interviews_*/<cycle>.md`.

Meanwhile: run a **provisional v0.1** of Task 03 with online-only data. This gives you an early Top-N candidate list to validate during the offline interviews.

### Week 5-6 — Aggregate v1.0, write report, feed downstream (Tasks 03 v1.0, 04, 05)

After offline data is in: re-run Task 03 with the full dataset. Write the RES report (Task 04). Append Top-N to your `IDEAS.md` (Task 05).

End of cycle. Total elapsed: 4-6 weeks. Total active work: 20-40 hours spread across that time.

## Common bootstrap gotchas

### "I don't know what local channels exist for my area"

Spend 2-3 hours googling before doing anything else. Search:
- "<your city> reddit"
- "<your city> forum"
- "<your city> community website"
- "<your city> facebook group"
- "<your city> news"
- Look on Wikipedia for your city for any "Communications and Media" sections

If your area has no local subreddit and no active local forum (rare for cities >20K, common for villages), focus more on offline channels (FB groups + interviews).

### "I don't know any local merchants"

Start with merchants you've personally bought from or whose service you've used. They already know you. Even 1-2 interviews with someone you know is more useful than 0 cold interviews.

### "I have no existing local website / asset"

That's fine. You'll just have weaker cold-start traffic for any product you eventually build. The methodology still works; you'll need to invest more in early SEO / FB group seeding for whatever you build.

### "What if I want to cover multiple cities?"

Don't. Run 3 cycles in one city first. Cross-city work dilutes attention and weakens the "deep local knowledge" advantage that's the point of this methodology. The skill explicitly refuses to expand prematurely.

### "What if my first cycle produces zero survivors?"

Possible outcomes:
1. **Your channels are too thin.** Add 2-3 more channels for the next cycle.
2. **You're applying the filters too strictly.** Re-read `docs/DOUBLE_HARD_THRESHOLD.md`'s "what's the AI-buildable shape?" section.
3. **Your area genuinely doesn't have AI-buildable + product-viable pains right now.** This is rare but possible in very small/very stable communities. Pivot to a different area or a different methodology.

## After the first cycle

- Write a retrospective in `WORKING_MEMO.txt`: what surprised you, what you'd change next cycle
- Schedule the next cycle (typically 3 months out)
- If you're going to act on a Top-N candidate, that's a separate decision and a separate project — this methodology stops at "here's the list"

## Long-term value

After 3 cycles:

- You have a calibrated set of channels for your area
- You have a stable interview network of friends + merchants who give better answers each time
- You have cross-cycle trend data (what's growing, what's fading)
- You've avoided spending a year building 1-2 dead products

That's the entire pitch. Cheap, repeatable, conservative pre-product research for a specific local market.
