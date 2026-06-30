## Revisions — resolving the critic review

> These revisions are written to integrate as one coherent layer on top of the existing page, not as isolated patches. Two changes below revise earlier copy choices (the hero "it works today" tense in **G3**, and the fractional-CMO equivalence in **G6**) — those are flagged explicitly. Where a gap requires a real-world input that does not yet exist (account credentials, founder biography, dollar values, cohort cap), it is marked **TODO (human)** and never fabricated.

---

### G1 — CTA destinations have no producer → Resolution

**Decision: the page does not ship until three live destinations return HTTP 200. This is a hard launch gate, added to the build checklist.** The page copy stays as written; what's added is the concrete wiring spec the CTAs route to.

Define three canonical destinations and route every CTA on the page to them (no other URLs anywhere on the page):

| CTA on page | Slug (relative) | Destination = what lives there |
|---|---|---|
| "Find My #1 Move — Free →" (primary, hero + repeated) | `/quiz` | The AI Marketing Move Finder™ — 7-question quiz form → archetype + #1 move result screen |
| "$27 Domination Matrix™ Starter" links | `/matrix-starter` | Hosted checkout for the $27 triage, then triage delivery |
| "Own the Engine for $97 →" (secondary + final CTA) | `/engine` | Hosted $97 checkout → fulfillment trigger (see **G2**) |

Wiring rules baked into the build:
- All three slugs resolve on the **same root domain** as the sales page. **TODO (human):** confirm the live domain and checkout platform account (e.g., the existing Stripe/Gumroad/ThriveCart account) — the slug structure above is fixed regardless of which is used.
- The two paid slugs (`/matrix-starter`, `/engine`) each point at a real, live checkout object with the price set to **$27** and **$97** respectively — matching the approved offer exactly. No new prices introduced.
- Pre-launch QA step (owner: build): click every button on the rendered page; each must resolve to its slug above with no 404/dead link. Page is blocked from publish until this passes.

---

### G2 — Deliverable + instant-delivery fulfillment has no producer → Resolution

**Decision: define and build the purchase → delivery automation before publish; it is part of the same launch gate as G1. The "instant delivery, start in minutes" promise stays — but only because we are now specifying the mechanism that makes it literally true.**

Concrete fulfillment path for the $97 core (`/engine`):
1. **One master Notion template** ("Domination Engine™ Operating Hub") is built once and contains: the operating hub, the 12–15 tool-agnostic workflows, the interpretation guide, and the 5-Move Sequence Map. This master is the single source of truth.
2. On successful $97 payment, the checkout fires a webhook → automation (Zapier/Make or the platform's native "deliver digital product" flow) that:
   - sends a **delivery email within 5 minutes** containing the Notion **"Duplicate this template"** access link + a short "start here" line pointing to the interpretation guide;
   - grants access to any gated bonus assets (see bonus list) via the same email.
3. Buyer clicks "Duplicate" → owns their own editable copy. This satisfies "buy it, own it, start in minutes" with zero manual touch.

Honesty constraint enforced: the delivered hub must actually contain the components the page promises **at time of publish**. Because the core is only ~60% built, **no claim of "instant access to the full Engine" may go live until the master template is populated with real workflows** (ties to G3). **TODO (human):** name the automation tool/account and the Notion workspace that hosts the master template.

---

### G3 — Engine/diagnostic is unbuilt/unvalidated; page sells a gated capability → Resolution

**Decision: launch of THIS page is gated on the offer doc's acceptance test G4 (diagnostic passes on 5–10 real business inputs). The page does not go live in its current "it works today" voice until G4 passes.** This explicitly revises the hero/Section-5 present-tense claims ("The Domination Engine™ does," "The Engine reads your situation and returns…") — those tenses are only permitted once G4 is green.

Two-state launch policy:

- **State A — G4 PASSED (full launch):** ship the page exactly as written. The present-tense capability claims are now true and substantiated by the passed acceptance test.
- **State B — G4 NOT YET PASSED (founding-member pre-sale only):** the page may still run, but the hero and Section 5 switch to the **building-in-public / founding-cohort** frame and the offer becomes a **founding-member pre-sale** (this is the real G17 mechanic, and it dovetails with the urgency fix in **G4**). Required copy changes for State B:
  - Hero subhead final line changes from "Own it once for $97" to: *"Join the founding cohort and lock the Engine at $97 — own it forever as we ship it live."*
  - Section 5 Step-1 honesty line becomes: *"Founding members shape the diagnostic on real businesses before it opens to everyone."*
  - A one-line status banner above the fold: *"Founding-cohort pre-sale — the Engine is live for the quiz and shipping to full capability now."* (Only claim what is genuinely live at that moment.)

**TODO (human):** record the G4 pass/fail status before choosing State A or State B at publish time. Do not assert State A claims while in State B.

---

### G4 — No genuine urgency / scarcity → Resolution

**Decision: replace the flat "own it forever, no rush" framing with the real Founding-Member Charter ramp (the G17 mechanic that already exists in the offer). This revises the hero/Section-3 "no pressure" tone — the own-forever benefit stays, but "no rush" is removed because it actively suppressed conversion.**

The Founding-Member Charter (real scarcity, two genuine levers — a cap and a price step):

- **$97 is the founding-member price.** It is real and time/quantity-bound: the first cohort gets the Engine at $97; once the cohort closes, the standing price steps up.
- **Add a dedicated urgency block** before the final CTA and a one-line urgency reminder in the hero micro-trust area:

  > **Founding-Member Charter — closing at [CAP] members.**
  > You're early. The first **[CAP]** founding members own the full Domination Engine™ for **$97 once**. When the cohort closes, the price moves to **[STANDING PRICE]** and the founding bonuses retire. This isn't a fake countdown — it's a real cohort with a real cap, and it does not reopen at this price.

- **Honesty guardrails (so this stays real, not invented):** the counter/deadline must be wired to the **actual** cap or close date — no resetting timers, no evergreen fake-deadline scripts.
- **TODO (human):** set the real **[CAP]** (number of founding seats) and the real **[STANDING PRICE]** the price ramps to after close, and the close trigger (seats sold OR a fixed date). Do not publish the urgency block with placeholder numbers — these are real business commitments, not copy.

This keeps the touchstone intact ($97 you pay once and own forever) while making the $97 a genuinely time/quantity-limited founding price.

---

### G5 — No authority / founder story → Resolution

**Decision: add a dedicated "Why I built this" founder section between Section 5 (How it works) and Section 6 (Proof), since with proof suppressed at launch the founder is the only live credibility lever.** The persuasive structure and connective copy are written below; the biographical facts are real inputs and are marked TODO — none are invented.

Section placement and angle (write to the "sequencing" throughline, not a generic résumé):

> ## Why I built the Engine
>
> I built the Domination Engine™ because I watched capable operators — people running real businesses — freeze. Not from a lack of tools. From a lack of a next move. [Founder, first person.]
>
> **TODO (human) — Sue to supply, all must be true and verifiable:**
> - One specific, dated origin moment: the business/client situation where she realized the problem was *sequencing*, not tools.
> - 1–3 concrete credibility facts she can stand behind (years operating, businesses/clients advised, the orchestrator she built — already real per the spec's "13 skills + decision layer"). State only what is documented.
> - One sentence on *why she's the person to make this judgment call* — the decision-layer logic she encoded into the Engine.
>
> The fixed, non-fabricated closing line (safe to ship as written):
> *"I didn't build another tool to add to your pile. I built the layer that tells you which one to pick up first — because that's the decision I kept making for operators by hand, and the one I knew a system could make better."*

Credibility hook that ties to real assets (no fabrication needed): the founder section may truthfully reference the **proprietary Orchestrator/Decision Layer** and the **5-Lens Critic Pack** described in the offer's proprietary-tech section as things she built — these already exist in the spec.

---

### G6 — Fractional-CMO equivalence overclaim → Resolution

**Decision: drop the dollar-equivalence claim everywhere. This revises Section 2's anchor framing.** We keep the *honest category comparison* (agencies/consultants are a high-cost way to buy judgment) but remove any sentence asserting the $97 asset *delivers* what a fractional CMO sells for thousands.

Concrete copy changes:
- **Remove** any phrasing like "the judgment a fractional CMO sells for thousands a month, for $97."
- In Section 2, the agency/consultant line stays as an honest description of the category but is reframed from equivalence to *contrast of approach*:
  > *"Agencies and consultants can give you judgment — but at agency prices, on multi-month commitments, and they still usually leave you to execute. The Engine gives you the sequencing decision and the workflow to run it, and you own it."*
- Wherever the value of the judgment is described, use: *"the kind of sequencing judgment you'd normally pay a strategist for"* — **no dollar equivalence, no "replaces a CMO" claim.**
- Compliance note baked into the page's voice rule: no claim that the $97 product *is* or *replaces* a human strategic service. This protects against refund/FTC exposure and preserves the candor the proof section depends on.

---

### G7 — Differentiation asserted but never demonstrated → Resolution

**Decision: embed a concrete, clearly-labeled *illustrative* sample output on the page (in Section 4 or 5), so the reader who won't take the quiz still sees "diagnosis → ordered moves."** This is a product demonstration with a fictional example business — **not** a testimonial or results claim, and it is labeled as such so it can't be read as proof of outcomes.

Add this block (mark it visibly as a sample, not a customer result):

> **What the Engine actually hands you — a sample.**
> *(Illustrative example, not a customer result. Your output is generated from your own answers.)*
>
> **Situation in:** a 2-person service business, ~1,500 email list, posts inconsistently, "tried everything," no offer ladder.
> **Archetype:** *Buried Operator — strong delivery, no marketing system.*
> **Your sequenced moves (the Engine's output):**
> 1. **Move 1 — Fix the offer before the funnel.** Workflow: *Offer-Clarity pass.* Why first: traffic to a fuzzy offer wastes everything downstream.
> 2. **Move 2 — Reactivate the list you already own.** Workflow: *Dormant-list reactivation sequence.* Why second: fastest revenue with zero new spend.
> 3. **Move 3 — One repeatable content engine, not five channels.** Workflow: *Single-channel cadence.*
> 4. **Move 4 — Capture > broadcast.** Workflow: *Lead-magnet + opt-in.*
> 5. **Move 5 — Only now, paid amplification.** Workflow: *Cold-traffic test.*
>
> Notice what makes this *not* a prompt pack: it told you what to do **first** and **why this order** — that's the decision layer doing the job a list of prompts never does.

This shows (rather than asserts) the difference between a sequenced decision and an inventory of prompts. The example business is explicitly fictional/illustrative, so no fabricated proof is introduced. **TODO (human):** once G4 produces real sample outputs, swap this illustrative example for an Engine-generated one (still labeled "sample," not a customer testimonial).

---

### G8 — No value-stack dollar figures; price stands naked → Resolution

**Decision: replace the lone naked anchor with a per-component value stack that sums to a stacked total, then reveal the $97 founding price beneath it — the Hormozi value-equation made visible.** The *structure*, math, and copy are fixed below; the individual dollar values are real business inputs and remain **TODO (human)** (the offer doc itself flags them TODO — they may not be invented here).

Build this stack block directly above the price/CTA, using the components already approved (no new components):

| Component (approved) | Stacked value |
|---|---|
| The Orchestrator / Decision Layer | $[A] **TODO (human)** |
| 12–15 tool-agnostic workflows | $[B] **TODO (human)** |
| Notion/Sheets Operating Hub | $[C] **TODO (human)** |
| The Interpretation Guide *(keepable bonus)* | $[D] **TODO (human)** |
| The 5-Move Sequence Map *(keepable bonus)* | $[E] **TODO (human)** |
| Marketing Skills Library — Template Pack *(keepable bonus)* | $[F] **TODO (human)** |
| Founder's Books #1–2, Swipe File, Mini-Tool *(keepable bonuses)* | $[G] **TODO (human)** |
| **Total real value** | **$[A+…+G] TODO (human)** |
| **Founding-member price** | **$97 once — own it forever** |

Fixed copy beneath the stack (ships as written):
> *"Add it up and it's worth a multiple of $97. You pay $97 once and own all of it — and you keep every bonus even if you ask for a refund."*

Value-assignment rules for the human filling the TODOs (so the numbers stay defensible, not inflated):
- Each per-component value must be **justifiable against a real comparable** (what the buyer would pay for that thing standalone or its nearest market equivalent). No round-number-for-effect inflation.
- The stacked total should make $97 read as obvious relief **without** any "$X,XXX value" claim that can't be defended line-by-line.
- This stack **replaces** the single fractional-CMO dollar anchor removed in **G6** as the page's primary value-justification device.

**TODO (human):** assign defensible dollar values $[A]–$[G] (Sue / asset inventory) before publish. The page may not go live with bracket placeholders in the value column.
