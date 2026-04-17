# local-pain-finder

> A markdown-only methodology + Claude Code skill for **finding real, AI-buildable product opportunities in your local market** — without guessing.

## What it is

`local-pain-finder` is a **pain-discovery engine** packaged as a Claude Code skill. It guides you (with Claude) through a repeatable quarterly cycle:

1. **Collect** real complaints from multiple local channels (forums, news, social, interviews)
2. **Filter** them through two hard thresholds (AI-buildable + product-viable)
3. **Score** survivors on 4 dimensions (frequency × impact × AI feasibility × product reality)
4. **Grade** by cross-channel signal strength (strong / medium / weak)
5. **Output** a Top-N list of pains worth building for

Built for indie developers and small teams who want to **stop guessing what to build** and start with verified local pain points.

## Why it exists

Most product ideas die because the founder built something nobody asked for. The usual fixes (user interviews, surveys, market research) are either too expensive for indie devs or too easy to fake.

This skill is the cheap, repeatable middle path:
- **Multi-channel cross-validation**: a complaint counts only if 2+ independent channels say it
- **Every pain is traceable**: original URL / screenshot / interview note required, no AI hallucinations
- **Two hard filters strip false positives**: ~50% of raw pains get cut before scoring even starts

In a real first-cycle test (5 channels, 39 raw pains), only **1 candidate** survived both filters. That's a feature, not a bug.

## Who it's for

- Solo developers / indie founders looking for their next product
- Small teams with no UX research budget
- Anyone whose execution skill is "AI-assisted software development" (web apps, mobile apps, automation)
- People targeting a **specific local market** (a city, town, or geographic community) rather than "everyone on the internet"

## What's in the box

```
local-pain-finder/
├── SKILL.md                    # The skill itself — Claude reads this when invoked
├── docs/                       # The methodology, explained
│   ├── METHODOLOGY.md
│   ├── DOUBLE_HARD_THRESHOLD.md
│   ├── SCORING.md
│   ├── SIGNAL_GRADING.md
│   └── HOW_TO_BOOTSTRAP.md
├── templates/                  # File scaffolding for a new project
│   ├── AGENTS.md
│   ├── PRD.md
│   ├── WORKING_MEMO.txt
│   ├── docs/
│   ├── milestones/
│   └── plans/
└── examples/
    └── city-x-sample/          # Fully anonymized real first-cycle output
```

## Install

### Option A: As a Claude Code skill (recommended)

Clone into your Claude Code skills directory:

```bash
git clone https://github.com/<your-username>/local-pain-finder.git ~/.claude/skills/local-pain-finder
```

Then in Claude Code, type `/local-pain-finder` to invoke it.

### Option B: Standalone reference

Just clone the repo anywhere and read `SKILL.md` + `docs/METHODOLOGY.md` to apply the methodology manually.

```bash
git clone https://github.com/<your-username>/local-pain-finder.git
cd local-pain-finder
```

## Quick start

1. Decide your **target area** (e.g., "Springfield, Ohio" or "your home village")
2. Decide where the output goes (a downstream `IDEAS.md` or similar idea pool)
3. In Claude Code, run `/local-pain-finder` and answer the bootstrap questions
4. Claude scaffolds a new project from `templates/`, replacing placeholders with your inputs
5. Run the 5-task cycle (Tasks 01 → 05)
6. Get your first pain-point Top-N list in 2-4 weeks of part-time work

Full step-by-step in [docs/HOW_TO_BOOTSTRAP.md](docs/HOW_TO_BOOTSTRAP.md).

## A real example

[examples/city-x-sample/](examples/city-x-sample/) contains the full anonymized output from the first real run of this methodology — a 5-channel sweep of a 50,000-person city that produced 39 raw pains, 1 survivor, and a clear MVP recommendation. All identifying information has been replaced with `City X` / `Owner` / etc.

## Core principles

1. **No pain without a source link.** AI-invented pains are worthless. Every entry traces back to original evidence.
2. **No score without justification.** "I feel like a 7" is banned. Every dimension cites where the number came from.
3. **No Top-N without two hard filters.** AI-buildable AND product-viable, both must pass.
4. **No claim without cross-channel proof.** Strong signal = 3+ independent channels. One channel = weak by definition.
5. **No personal data without consent.** All public-channel scrapes get anonymized before archiving.

Full list in [templates/docs/GOLDEN_PRINCIPLES.md](templates/docs/GOLDEN_PRINCIPLES.md).

## Limits

- **Not a market sizing tool.** Tells you what people complain about, not how big the market is.
- **Not a substitute for user interviews on a specific product.** It tells you what's worth building; you still need to talk to users about how.
- **Markdown-only by design.** No code, no UI, no database. If you want automation, fork it after running 2-3 cycles manually.
- **Designed for small geographies (5K-200K people).** Bigger markets need different sampling strategies.

## License

[MIT](LICENSE) — use it, fork it, sell what you build with it. Keep the copyright notice.

## Contributing

PRs welcome, especially:
- Channel taxonomies for non-English-speaking regions
- Improvements to the scoring rubric
- More anonymized example cycles

Open an issue first if you want to discuss a non-trivial change.

## Acknowledgments

This methodology was developed iteratively while running the first real cycle. The `examples/city-x-sample/` shows what early outputs actually looked like, including all the filtering that happened.
