## Revisions — resolving the critic review

> These revisions are written to integrate as a single coherent layer on top of the artifact. Where a revision **changes an earlier choice in the artifact, it says so explicitly** (look for **CHANGES THE ARTIFACT**). Where closing a gap requires a real-world input nobody has supplied yet (a name, a number, a confirmed commitment, a captured result), it is marked **TODO (human)** rather than fabricated. The mechanisms, sequencing, policies, and structures below are concrete decisions you can build and act on; only the unknown facts remain open.

---

### Governing sequence (resolves the ordering that several gaps depend on)

Because four HIGH gaps (A, C, D, G-B) are really one question — *"in what order does this thing become real, get proof, and get sold?"* — they are resolved by one shared launch sequence. Every gap below plugs into it.

1. **Phase 0 — Finish + gate.** Complete the core build; pass acceptance test G4. (Resolves G-D.)
2. **Phase 1 — Pilot for proof.** Closed free/discounted pilot cohort → capture real results. (Resolves G-C.)
3. **Phase 2 — Build the machine.** Stand up checkout→provisioning, the sales page/quiz funnel, and nurture sequence. (Resolves G-A, G-G.)
4. **Phase 3 — Founding pre-sale.** Open to warm/partner reach against a real cohort deadline. (Resolves G-B reach + G-G deadline.)
5. **Phase 4 — Scale.** Only after backend LTV is measured do we test cold paid traffic. (Resolves G-B economics.)

The pricing-ramp dates in the artifact's final section now chain to the **Phase 3 open date**, not to a free-floating "reach figure." (See G-B.)

---

### G-A — No checkout / provisioning / fulfillment pipeline behind "instant delivery" → Resolution

**Decision — build this exact pipeline as a Phase 2 gate before any paid window opens:**

- **Payments:**
  - $27 triage and $97 core → **Stripe Checkout** (one-time, single payment links).
  - $497/mo Command Room™ → **Stripe Billing** (recurring subscription, cancel-anytime, no contract).
  - $7,500–$18,000 DFY → **Stripe-issued invoice**, billed 50/50 (see G-E).
- **Provisioning (the "instant access" engine):**
  - On the Stripe `checkout.session.completed` / `invoice.paid` webhook, an automation (Zapier/Make or a small webhook handler) fires three actions: (1) email the buyer their **Notion hub "Duplicate" template link** (self-serve, instant, idempotent), (2) record the buyer + entitlement tier in a single source-of-truth sheet/CRM, (3) for the $497/mo tier, grant access to the gated Command Room space.
  - Subscription access is gated by a membership layer (Whop or MemberStack) tied to Stripe subscription status, so a failed/cancelled payment auto-revokes Command Room access.
- **Refunds:** Processed in the Stripe dashboard; the same webhook on `charge.refunded` flips the buyer's entitlement to "refunded — keep bonuses" (consistent with the keepable-bonus guarantee) but revokes recurring access.
- **Acceptance test (must pass before Phase 3):** Run three live end-to-end transactions — one one-time, one subscription, one refund — and confirm each produced correct access provisioning and correct revocation. Owner: **TODO (human)** — assign one named pipeline owner.

This is the missing "producing system" for the delivery promise; nothing in this pipeline depends on unavailable facts except the owner's name.

---

### G-B — No traffic/reach mechanism and no funnel economics → Resolution

**Decision on channel (acknowledging the domain reality that a $48.50–$97 front end will not fund cold paid acquisition at launch):**

- **Launch reach = warm + partner + organic only.** Primary acquisition for Phases 3 is: (1) the founder's existing audience/list, (2) confirmed **JV/affiliate partner** promotions to their lists, (3) organic content all pointing to the FREE Move Finder™ quiz as the top-of-funnel lead magnet. **Paid traffic at launch is limited to warm retargeting** of quiz-takers and page-visitors.
- **Cold paid is deferred to Phase 4** and gated on measured backend LTV — explicitly, we do not buy cold traffic until we know the realized $497/mo and DFY conversion off a quiz lead. This makes the front end an intentional **break-even/loss-leader**; margin lives on the recurring and DFY rungs.
- **The "reach figure" (the input that gates the launch date) now has a producer and a formula instead of a bare TODO:**
  - `Launch reach forecast = (founder list size × expected quiz click-through) + (Σ confirmed partner audience reach × expected partner CTR)`.
  - Producing task owner and the four real inputs (founder list size, partner commitments + audience sizes, observed CTRs) are **TODO (human)** — these are facts we don't have and must not invent. But the date is no longer blocked on a mystery; it is blocked on these four named, gatherable numbers.
- **Funnel economics to track from the first dollar (so Phase 4 can decide):** front-end conversion (quiz→$27→$97), backend take-rate ($97→$497/mo and →DFY), and 90-day revenue per quiz lead. Targets/thresholds: **TODO (human)** — set once pilot + first-cohort actuals exist; do not pre-commit a fabricated CAC.

---

### G-C — No mechanism to generate the seed proof the offer is gated on (proof↔revenue deadlock) → Resolution

**Decision — break the G5↔G17 deadlock with a free-pilot bootstrap that produces proof without first requiring paid sales:**

- **Phase 1 closed pilot cohort.** Recruit a small founding pilot group from the founder's network and warm partners, given **free or steeply discounted access** in exchange for (a) documented before/after results and (b) signed testimonial/use-of-results consent. Target: enough to clear the existing acceptance gate of **≥3 documented core results + ≥1 DFY case**. Recruiting list and owner: **TODO (human)**.
- **Results-capture method (concrete, so the proof is real and defensible):** structured intake at start (captured baseline / "before" state + the move the Engine recommended) → 30-day structured follow-up ("after" state, what they executed, outcome) → consent form. Only outcomes the pilot participant confirms in writing may be published.
- **This resolves the circularity:** proof (G5) is produced by *free* pilots, so it does not require the paid sale; the paid founding pre-sale (G17) then runs *after* proof exists. No real dollars are required before proof, and no proof is fabricated — the Perceived Likelihood section stays TODO-gated until these captured results land, exactly as the artifact insists.

---

### G-D — 60%-built core vs "instant delivery" contradiction → Resolution

**CHANGES THE ARTIFACT.** The artifact currently claims the $97 core is "**instant delivery — you're inside the hub right away. No 'wait for the cohort.'**" That claim is amended, because the core is 60% built.

- **Phase 0 build completion is a hard gate:** finish the remaining 40% (the 12–15 workflows + decision-layer surfacing) and pass acceptance test G4 **before any paid window opens.** No paid sale of the full core occurs until the thing sold exists.
- **Revised delivery promise (replaces the "instant delivery, no wait" wording for the core):** *What ships the instant you buy* = immediate hub access + the working Engine diagnostic/decision layer + every workflow completed to date. If any workflows remain in the founding window, they are delivered on a **published build cadence** stated on the sales page ("founding members get the working Engine today and each remaining workflow on [schedule]"). This is framed honestly as a **founding-member build-along**, not a finished-shelf product, and the founding price reflects that.
- **Net effect:** "instant" now describes *access and the decision layer* (true on day one), not "100% of workflows finished." The Time-Delay friction-reducer copy must be updated to this wording so it no longer over-promises. Exact build-cadence dates: **TODO (human)** (depend on the real Phase 0 finish date).

---

### G-E — No risk reversal or proof on the high-ticket rungs ($497/mo, DFY) → Resolution

**Decision — extend guarantees up the ladder so the 30-day/$97 guarantee is no longer the only safety net (this ADDS terms the artifact's Guarantee section does not currently cover):**

- **$497/mo Command Room™:**
  - **First-month satisfaction guarantee** — full refund of the first month if cancelled within 30 days, and **cancel-anytime, no contract** (already true via Stripe Billing in G-A).
  - **Delivery commitment in lieu of a revenue promise** (we cannot honestly guarantee revenue per the artifact's results-may-differ disclaimer): every paid month includes the monthly Engine drop + at least one 5-Lens Review on the member's real output + the monthly live Sequencing Room — if a month's core deliverable doesn't ship, that month is credited.
- **DFY $7,500–$18,000 — milestone guarantee, not a revenue guarantee:**
  - Billed **50% deposit / 50% on install acceptance.** The install must pass a written **acceptance checklist** (Engine installed, customized to the client's inputs, first 2–3 moves configured, hub live). **If the install milestone is not delivered to the checklist, the deposit is refunded.** Next phases don't begin until the prior milestone is signed off.
- **Proof on the high-ticket rungs:** the **≥1 DFY case study** captured in G-C is the proof attached to the DFY rung; pilot Command Room results back the subscription rung. Until those exist, the high-ticket sections stay TODO-gated (no fabricated proof).

This is consistent with the disclaimer: every high-ticket guarantee is **satisfaction/delivery/milestone-based**, never a promise of a specific business result.

---

### G-F — No demonstrable differentiator vs free ChatGPT / vs competitors → Resolution

**Decision — answer the single biggest cold objection now with content we genuinely have, and give the competitor teardown a real task instead of a bare TODO.**

- **"Why not just ask ChatGPT for free?" — concrete on-page rebuttal + demo:** A free LLM answers the question you already knew to ask; it does not tell you **which** move to make first for **your** situation, in what order. The differentiator is **sequencing + judgment + execution**, not access to a model. Build a **side-by-side before/after demo** for the sales page and email 3: left = a blank-prompt ChatGPT answer ("what should I do for marketing?") returning a generic undifferentiated list; right = the Engine returning a **ranked 5-move sequence for the buyer's archetype, each with a copy-paste workflow**. (The Engine is tool-agnostic, so it runs *on top of* whatever LLM they already pay for — it's not a competitor to ChatGPT, it's the missing decision layer.)
- **Concrete differentiator list (all real, drawn from the artifact's own assets) to put in the Differentiators section:**
  1. **A decision/sequencing layer** that ranks *which* move and *what order* — vs a blank prompt box.
  2. **An owned, tool-agnostic asset** you keep forever — vs a rented subscription or a prompt pack you have to operate yourself.
  3. **The 5-Lens Critic review** on your *real* output (Command Room) — a structured fix-list no free tool or generic course gives.
  4. **A curated, copy-paste workflow library** per move — execution, not just advice.
- **Steal-Optimize competitor teardown — now a defined task, not a floating TODO:** pick **3 named competitors** (the real comparison set), and for each capture: price, what they deliver, their guarantee, and the one place the Engine is provably above-and-beyond. Competitor names + filled teardown: **TODO (human)** (we won't invent competitors or claims) — but the method, the deliverable, and the four columns are now specified, and the "vs free LLM" objection (the highest-volume one) is answered above without waiting on it.

---

### G-G — No conversion vehicle, nurture sequence, or deadline-funnel mechanics → Resolution

**Decision — specify the full path from a quiz lead to a closed sale (Phase 2 build):**

- **Conversion vehicle:**
  - FREE **Move Finder™ quiz** → results page that delivers the archetype + #1 move **and** presents the **$27 triage** as the immediate tripwire.
  - A **long-form sales page** for the $97 core (problem → dream outcome → proof → offer/stack → bonuses → guarantee → pricing ramp), with the G-F before/after demo embedded.
  - The $497/mo and DFY rungs are presented as the natural next dose post-purchase (in-hub upsell + email), not on the cold page.
- **Nurture / follow-up — a fixed 5-email sequence triggered on quiz opt-in:**
  1. Deliver the quiz result + archetype (value first).
  2. Founder story + the "drowning in tools, no sequence" problem.
  3. **The offer + the "why not ChatGPT free?" rebuttal** (G-F demo).
  4. **Proof** — the captured pilot results/case (from G-C; until real, this email is held, not faked).
  5. **Deadline / close** — founding-cohort price and close date.
  (Plus an abandoned-checkout reminder off the Stripe session.)
- **Deadline-funnel mechanics (real, not fake-evergreen):** urgency is anchored to a **genuine founding-cohort close date** and the real capacity ceilings already in the artifact (Command Room SLA seat cap; DFY concurrency cap). When the founding cohort closes, founding pricing ends and the ramp steps to the next published phase. No countdown is shown that doesn't correspond to a real cohort/seat limit. Exact dates: **TODO (human)** — set off the Phase 3 open date in the governing sequence.

---

### Integration check

- "Instant delivery" is the only artifact claim **changed** (G-D); the Time-Delay friction-reducer and Touchstone-supporting copy must adopt the revised "instant access + published workflow cadence" wording so nothing contradicts.
- All new guarantees (G-E) are satisfaction/delivery/milestone-based, preserving the artifact's results-may-differ disclaimer — no revenue is ever promised.
- All proof remains TODO-gated until the G-C pilots produce real, consented results; no number, testimonial, competitor, or CAC has been invented to close a gap.
- The pricing-ramp phases now chain to one anchor (Phase 3 open date), which chains to four named, gatherable inputs rather than an unsourced "reach figure."
