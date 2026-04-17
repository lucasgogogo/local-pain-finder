# City X Pain Finder — Project Rules

> Example of a bootstrapped `AGENTS.md`. All `{{...}}` placeholders from the template have been resolved. Compare against `templates/AGENTS.md` to see the substitutions.

---

## Project identity

This project runs structured local pain-discovery cycles for **City X** (~50,000 pop., prairie region). Each cycle collects evidence from local channels, applies two hard thresholds (AI-buildable + Product Reality), scores survivors on 4 axes, and produces a RES report whose Top-N pains feed into a downstream candidate pool (`../CityX-Ideas/IDEAS.md`).

This project does NOT build any of the discovered products. It is a discovery + filtering engine only.

## Owner

Owner: **Pat** (existing assets: a local secondhand-goods website with ~3,000 monthly visitors and a 1,200-member Facebook community group).

## Downstream consumer

`../CityX-Ideas/IDEAS.md` — a separate project where Pat tracks build candidates. This project appends to it, never modifies existing entries.

## Cycle cadence

Quarterly. Cycle 1 = 2026-Q2. Each cycle runs the 5-task workflow (online sweep → offline sweep → aggregate + score → write RES → feed downstream).

## Required reading at session start

| File | When to read |
|------|-------------|
| `AGENTS.md` (this file) | Every new conversation |
| `docs/PRODUCT_SCOPE.md` | Before any work; before changing scope |
| `docs/GOLDEN_PRINCIPLES.md` | Before any work; for self-check |
| `PRD.md` | Every new conversation |
| `milestones/` | Every new conversation |
| `plans/active/` | Every new conversation |
| `docs/CHANNELS.md` | Before any data collection task |

## Workflow stages

Stage 0: **Locate** — confirm Milestone + Task exist before doing anything
Stage 1: **Plan** — list intended file changes; wait for Pat's "ok"
Stage 2: **Execute** — make changes; do not pause to ask mid-flight
Stage 3: **Self-check** — verify against GOLDEN_PRINCIPLES and CHANNELS
Stage 4: **Document** — close out: update Task status, archive, update reading-list files

## Hard rules

- **No source-less pains.** Every pain in any output traces to an evidence URL or `data/raw/` path.
- **Anonymization before archiving.** No usernames, no phone, no email, no address in any `data/raw/` file.
- **Append-only writes to `../CityX-Ideas/IDEAS.md`.** Never edit or delete existing entries there.
- **No writes outside this project + IDEAS.md.** Do not touch any other Pat project on the machine.
- **Cycle period is fixed at start.** 2026-Q2 channel inventory + collection strategy do not change mid-cycle.

## Mechanism file routing

- New fact, rule not stable yet → open `docs/research/RES-NNNN-<short>.md`
- Long-term system rule changed → open `docs/decisions/ADR-NNNN-<short>.md`
- Data pollution / wrong output sent downstream → open `docs/incidents/INC-YYYYMMDD-<short>.md`
