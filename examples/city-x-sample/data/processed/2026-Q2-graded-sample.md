# City X 2026-Q2 — Graded pain output (sample)

> Sample of what `data/processed/<cycle>-graded.md` looks like at the end of TASK-003. This is the City X cycle-1 v0.1 result (online channels only, before TASK-002 interviews completed). Trimmed to essential structure for the example.

---

## Filter setup

- **Both hard thresholds applied:** ① AI-buildable (0/1) ② Product Reality ≥ 3/4 (0/1)
- **Top-N gate:** AI-Feasibility ≥ 2 AND Product-Reality ≥ 2

## Master ranking (descending total score)

| Rank | ID | Pain | Total | Signal | AI-Feas | Prod-Real | Top? |
|------|----|------|-------|--------|---------|-----------|------|
| 1 | **T-001** | Local services match (MVP slice: "find a cleaner") | **9.0** | weak (single channel, multiple intra-channel cross-mentions) | 3 | 3 | ✅ **only candidate** |

**Only 1 of 7 cycle-1 v0.1 candidates passed both hard thresholds.** The other 6 (T-002a/b/c, T-003, T-004, T-005a/b, T-006, T-007) were eliminated by the Product Reality threshold.

Detailed elimination reasons in the companion `scored.md` "Eliminated candidates" section (not shown in this example).

---

## v0.1 sole recommendation: T-001 Local services match

### Opportunity description

City X residents looking for local trades (cleaners, contractors, electricians, hairdressers, plumbers, repair) currently rely on the local community forum + Facebook DMs + word-of-mouth. There is no standardized matching tool. The `Service Wanted` subcategory on the local classifieds site sits long-empty — itself a reverse signal that demand exists but no infrastructure captures it.

### MVP slice

**Start with "find a cleaner" only — do not attempt a full multi-category platform on day 1:**
- Cleaning is a high-frequency, low-friction service category in small cities
- One verbatim record (community_user_025: a back-injured resident shuffled between cleaners by phone for 2 weeks) provides a direct user story
- Once the single category proves out, expand to plumbers / hairdressers / contractors

### AI-buildable form

A web app: cleaner profiles + verified reviews + transparent pricing + real-time availability flag.

- **Cold-start data:** historical "find a cleaner" threads from the community site + Pat's existing local merchant network from the secondhand-goods site + public Google Maps data
- **Core features:** cleaner profile + review history + one-click request + price quote collection
- **Future modules:** merchant availability hours (T-003 sub) / policy aggregation (T-007 sub) / remote-coordination for off-site family (T-006 sub)

### Product Reality 4/4 evidence

| Dimension | Why it holds |
|-----------|--------------|
| Findable | Pat's secondhand-goods site already drives local traffic + SEO ("cleaner city x") + Pat's Facebook groups can broadcast |
| Cash-in frequency | Every time a resident needs a service, the tool is used — high stickiness |
| Cold-start data controllable | Pat's merchant network = natural seed pool + community forum has historical Q&A archive + Google Maps public data |
| Low 3rd-party dependency | Cleaners just need to opt-in. No government / medical / large enterprise required |

### Signal grade

**Weak** (single online channel cross-mentioned the pain in multiple threads; cycle 1 v0.1 has no offline cross-validation yet).

Cycle 1 v1.0 (after TASK-002 completes) expected upgrade path:
- FB group question post returns ≥ 5 "find a service" mentions → upgrades to medium
- ≥ 3 friend interviews mention finding cleaners / plumbers / contractors as a real pain → combined with FB, upgrades to strong
- ≥ 2 service-category merchant interviews mention "lead generation is hard" → bidirectional cross-validation, locks Product Reality at 4/4

### Key risks

- **Supply-side cold-start:** Will cleaners want to be on the platform? In a small city, some have all the work they need
  - Mitigation: prioritize Pat's existing merchant network for invite; pilot with 5-10
- **Demand-side cold-start:** Will residents think to come here instead of asking the forum?
  - Mitigation: route from Pat's existing site traffic; SEO-capture forum threads about finding services
- **Stickiness after one use:** What keeps someone coming back after they find a cleaner?
  - Mitigation: ship second category (plumbers OR hairdressers) within 4 weeks of category-1 launch

---

## v0.1 → v1.0 upgrade checklist

- [ ] FB question post answers categorized (≥ 5 "find a service" mentions = medium signal upgrade)
- [ ] ≥ 3 friend interviews categorized (verifies T-001 demand-side)
- [ ] ≥ 2 merchant interviews categorized (**most critical — decides whether T-001 keeps Product Reality 4/4**)
- [ ] T-001 frequency rescored (target: 9-10)
- [ ] T-001 impact rescored (interviews provide concrete numbers)
- [ ] T-001 signal grade target: weak → medium-strong
- [ ] Check whether interviews surface any new theme v0.1 missed (especially merchant B2B pains)
- [ ] Output `themes-v1.0.md` / `scored-v1.0.md` / `graded-v1.0.md`
- [ ] Begin TASK-004 RES-0001 writeup

---

## Why surfacing only 1 candidate is the engine working

A small city's pain mix is mostly:
1. Infrastructure / public services / physical economy (caught by hard threshold #1)
2. Among software-addressable pains, most depend on ongoing 3rd-party cooperation or have low stickiness (caught by hard threshold #2)

What's left — "AI can independently build + users can find it + cash-in is frequent + no 3rd-party dependency" — is genuinely rare in a 50,000-population market. Surfacing 1 strong candidate from 7 raw themes is exactly the throughput the double hard threshold is designed for.
