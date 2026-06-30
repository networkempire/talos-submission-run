# Campaign README

> **Status:** Build complete — ready for review and launch.
> Last updated: 2026-06-30

---

## 1. Campaign Summary

> _Fill the bracketed fields from `product-marketing.md` and `strategy/marketing-plan.md`._

This campaign promotes **[Product/Service Name]**, a **[one-line product description]** built for **[target audience / ICP]**. The core offer is **[offer + price/terms]**, positioned around **[primary value proposition / promise]**. We attract prospects with a free **lead magnet**, nurture them through an **email sequence**, and convert on a dedicated **sales page**, amplified across **[social/owned/paid channels]**. The goal of this launch is to **[primary measurable goal — e.g., generate X leads / Y sales / $Z revenue by DATE]**.

**Key metrics to track:** leads captured, email open/click rates, sales-page conversion rate, and total revenue against goal.

---

## 2. Assets & Where They Go

### 🎯 Live / Deployable Assets (publish these)

| Asset | What It Is | Where It Goes | Action |
|---|---|---|---|
| `content/sales-page.md` | The conversion page / offer copy | **Website / CMS** | Build into your site as the campaign landing/sales page; wire up checkout or CTA. |
| `content/email-sequence.md` | Nurture + launch email series | **ESP** (email service provider) | Load each email into your ESP, set automation triggers, and connect to the opt-in list. |
| `content/lead-magnet.md` | Free value asset / opt-in incentive | **Opt-in / Lead form** | Design/format as the deliverable, host the file, and attach it to your opt-in form & delivery email. |
| `distribution/social-posts.md` | Ready-to-post social content | **Scheduler** (Buffer/Hootsuite/Later/etc.) | Queue posts in your scheduler per the channel plan's timing. |
| `launch/launch-plan.md` | Day-by-day launch runbook | **Execute** | This is your operational checklist — follow it to coordinate the rollout. |

### 🗺️ Distribution & Strategy (reference / orchestration)

| Asset | What It Is | Action |
|---|---|---|
| `distribution/channel-plan.md` | Which channels, cadence, and sequencing | Use to schedule social, email, and any paid promotion; governs `social-posts.md` timing. |
| `strategy/marketing-plan.md` | Master strategic plan | Source of truth for positioning, goals, and timeline — read first. |
| `strategy/content-strategy.md` | Content themes, angles, funnel mapping | Reference while publishing assets; keeps messaging consistent. |
| `product-marketing.md` | Product positioning, messaging, value props | Pull headline/summary language for the sales page and emails. |

### 🔬 Research (inputs — keep for reference)

| Asset | What It Is | Action |
|---|---|---|
| `research/customer-research.md` | Audience insights, pains, desires, language | Reference for voice-of-customer copy and targeting. |
| `research/competitor-analysis.md` | Competitive landscape & differentiation | Reference for positioning and objection handling. |
| `strategy/psychology-insights.md` | Persuasion / behavioral insights | Reference to validate hooks, CTAs, and sequencing. |

### ✅ Critic / QA Reviews (validation — read before launch)

These are pre-launch quality checks. Review and resolve any open issues **before** publishing.

| Asset | Lens |
|---|---|
| `strategy/critic-plan-review.md` | Overall plan soundness |
| `strategy/critic-first-principles.md` | First-principles stress test |
| `strategy/critic-domain.md` | Domain/market accuracy |
| `strategy/critic-dependencies.md` | Cross-asset dependencies & gaps |
| `strategy/critic-premortem.md` | Failure-mode / risk premortem |
| `strategy/critic-sop-match.md` | SOP / best-practice compliance |

---

## 3. Recommended Execution Order

**Phase 0 — Orient (read first)**
1. `strategy/marketing-plan.md` — understand goals, positioning, timeline.
2. `research/customer-research.md` & `research/competitor-analysis.md` — ground yourself in audience + market.
3. `product-marketing.md` & `strategy/psychology-insights.md` — lock messaging and persuasion angles.

**Phase 1 — Validate (resolve before building)**
4. Work through the `strategy/critic-*.md` reviews. Address blockers flagged in plan-review, dependencies, and premortem first.

**Phase 2 — Build & Publish**
5. **Lead magnet** → format `content/lead-magnet.md`, host it, and wire delivery.
6. **Opt-in** → create the opt-in form/page and connect it to your ESP list.
7. **Sales page** → publish `content/sales-page.md` to your site; test all CTAs/checkout.
8. **Email sequence** → load `content/email-sequence.md` into your ESP; set triggers from the opt-in.

**Phase 3 — Schedule Distribution**
9. **Channel plan** → finalize cadence from `distribution/channel-plan.md`.
10. **Social** → queue `distribution/social-posts.md` in your scheduler per that cadence.

**Phase 4 — Launch**
11. **Execute** `launch/launch-plan.md` day-by-day. Monitor metrics and adjust.

**Phase 5 — Review**
12. After launch, compare results to the goal in the summary; capture learnings for the next campaign.

---

### Pre-Launch Checklist
- [ ] All critic reviews addressed
- [ ] Lead magnet hosted & delivery tested
- [ ] Opt-in form connected to ESP
- [ ] Sales page live; CTAs/checkout tested
- [ ] Email sequence loaded & automation triggers verified
- [ ] Social posts scheduled per channel plan
- [ ] Tracking/analytics in place for all key metrics
- [ ] Launch-plan owner & dates confirmed
