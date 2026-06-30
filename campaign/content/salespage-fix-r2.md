# Domination Engine™ — Sales Page REVISIONS (R2)

> Scope note: This section resolves the gaps transmitted in the R2 panel review (G1–G6, all HIGH).
> The review text was truncated after G6; only the gaps actually received are resolved here.
> Where a fix changes an earlier choice in the artifact, that change is stated explicitly.
> No proof, numbers, or credentials are invented; missing real inputs are marked **TODO (human)**.

---

## Revisions — resolving the critic review

### G1 — CTAs route nowhere / product not deliverable → Resolution

**Decision: split the launch into two page states, and a publish gate. The page does not go live in any state where a button routes to a destination that does not exist or a product that cannot be delivered.**

This changes the artifact's stated **Primary action** ("free quiz → $27 Starter → $97 Engine") for the *first* live version. The three-step funnel is the **State B** target, not the launch state.

**State A — Founding-Member Pre-Sale page (publishes first; aligns with offer doc G17).**
This is the only version that may go live before the build/acceptance gates pass. CTA wiring:
- Primary CTA changes from **"Find My #1 Move — Free →"** to **"Claim a Founding-Member Seat — $97 (locked-in, owned) →"**, routing to a live checkout (Stripe Payment Link or equivalent). **TODO (human):** create the checkout + product object and paste its URL here → `[[CHECKOUT-FOUNDING-97]]`.
- The page states plainly that the Engine is **in active build and ships to the founding cohort on [[BUILD-SHIP-DATE — TODO (human)]]**; founding members pay now, own forever, and get every drop. This is honest because it sells the real thing being built, not a fictional instant download.
- Secondary CTA: **"Not ready to buy? Join the founding list →"** routes to an email capture that exists today → `[[WAITLIST-URL]]` **TODO (human)**.
- The "Instant delivery" line in Section 4 is **changed for State A** to: "Founding members get access the moment the cohort ships, plus every update after." Remove the unqualified "start in minutes" claim until State B.

**State B — Full funnel page (publishes only after the G2 gate below passes).**
Restores the original quiz-first flow. Required producing tasks, each of which must exist and return a real URL before State B publishes:
| CTA on page | Must point to | Producer (TODO human to confirm built) |
|---|---|---|
| Find My #1 Move — Free | Live AI Marketing Move Finder™ quiz | `[[QUIZ-URL]]` |
| $27 Domination Matrix Starter | Live $27 checkout + triage delivery | `[[CHECKOUT-27]]` |
| Own the Engine — $97 | Live $97 checkout + Notion/Sheets hub provisioning | `[[CHECKOUT-97]]` + `[[HUB-TEMPLATE-URL]]` |

**Hard rule (add to page front-matter):** "Do not publish State B until every cell above resolves to a real, tested URL. Until then, only State A is live."

---

### G2 — Quiz is the proof substitute but its quality is gated/unverified → Resolution

**Decision: the page may NOT assert the quiz works until it passes its own acceptance gate (Phase 0, G4/G5 — pass on 5–10 real business inputs). Proof-by-quiz is a State-B-only mechanic.**

This changes Section 6 ("the free quiz works on your real situation… that's the proof") and the hero micro-trust line ("See the Engine work on *your* situation before you spend a cent"). Those lines are **removed from State A** and only return in State B.

- **State A proof substitute** (since the live quiz can't yet carry the load): use the **worked sample diagnosis from G5 below** plus the **founder story from G4**. State A makes no claim that the reader can run the quiz.
- **State B publish condition (explicit gate):** the quiz acceptance test (G4/G5 in offer doc) is marked **PASS** by a human, with the 5–10 input results retained. **TODO (human):** record gate result and date → `[[QUIZ-GATE-PASS — TODO (human)]]`. If the gate fails or is pending, State B stays unpublished and State A remains live.
- Replace the hero micro-trust line for State B with a claim the gate actually backs: "7 questions. No account. The Engine returns your archetype and #1 move on completion." (States the mechanic, not an unproven quality judgment.)

---

### G3 — No genuine urgency / scarcity → Resolution

**Decision: use the REAL founding-member mechanic from offer doc G17 (pre-sale + pricing ramp). No invented countdowns.** This directly fixes the artifact's urgency-suppressing line "Own it forever, no rush," which is **removed**.

Add a new urgency block (lives on State A; carries into State B until the ramp closes):

> **Founding-Member Window — real, and it closes.**
> - The Engine is being built with its first cohort. Founding members get the **$97 lifetime-owned price locked in** before it moves to its standing price.
> - **Founding cap: [[FOUNDING-CAP — TODO (human): real seat number, e.g. first N buyers]].** When the seats are claimed, the founding price and founding bonuses close — this is a real cap tied to onboarding capacity, not a fake timer.
> - **Price after the window:** the Engine's standing price rises to **[[POST-FOUNDING-PRICE — TODO (human)]]**; the $497/mo Command Room is the living tier above it.
> - Founding members also lock the **keepable bonus stack (Bonuses 1–7)** at founding terms.

**Honesty guardrail (keep on page):** every urgency element above must map to a real constraint (a real seat cap and a real scheduled price change). **Until the cap number and post-founding price are set by a human, State A runs the price-lock + "closes when the cohort fills" framing only** — never a fabricated number or date. Do not ship a dated countdown until `[[FOUNDING-CAP]]` and `[[BUILD-SHIP-DATE]]` are real.

---

### G4 — No authority / founder story → Resolution

**Decision: add a dedicated founder/authority section ("Who's behind the judgment").** On a deliberately proof-light page, the credibility of the judgment-maker is the product, so this section is mandatory in **both** States.

Concrete section structure and copy frame (facts to be supplied by Sue — flagged, not fabricated):

> ## Who's behind the Engine
> The Domination Engine™ wasn't assembled from a swipe file. It was built by **[[FOUNDER-NAME — TODO (human)]]**, who **[[FOUNDER-CREDENTIAL: the single most relevant, verifiable proof of marketing judgment — e.g. years operating / results built / role — TODO (human)]]**.
>
> The origin: after watching capable operators drown in AI tools while still asking "but what do I actually do first?", [[FOUNDER-FIRST-NAME]] built the decision layer that became the Engine — the **same orchestrator (13 skills + decision layer) that's already 60% built and running** today. The Engine is the sequencing brain [[FOUNDER-FIRST-NAME]] uses to decide which move comes next — productized so you can use it on your own business.
>
> **Why it's me telling you this and not a wall of testimonials:** the Engine is new. I'd rather show you the system working and stake my name on the judgment than fake proof I haven't earned. — *[[FOUNDER-NAME]]*

- **Allowed-to-state-today facts** (real per offer doc, may be used verbatim): the orchestrator is 60% built on a working system of 13 skills + a decision layer; the diagnostic must pass a formal acceptance test before full build.
- **TODO (human):** founder name, photo, and ONE verifiable credential. **Do not publish either State without at least the name + one real credential.** No invented titles, client counts, or outcomes.

---

### G5 — Differentiation asserted but never demonstrated (looks like a prompt pack) → Resolution

**Decision: add a "Watch it think" show-don't-tell section containing a clearly-labeled ILLUSTRATIVE sample run** — a worked example of input → archetype → ordered moves → one workflow excerpt. This is a product demonstration of how the decision layer behaves, **explicitly marked as an illustrative example, not a customer result** — so it adds zero fabricated proof.

> ## Watch the Engine think (illustrative example — not a customer result)
> *This is a sample of what the decision layer does with a situation. It shows the mechanic; your inputs produce your own sequence.*
>
> **You tell it:** "Established service business, ~[[X]] email subscribers, no paid ads, inconsistent content, strong past-client base, limited time."
>
> **The Engine returns — not a prompt pile, but an ordered decision:**
> 1. **Move #1 (do first): Reactivate past clients** — highest-leverage because the asset already exists and converts fastest. *Why first: warm > cold; fastest revenue per hour.*
> 2. **Move #2: Systematize one repeatable content format** — before scaling reach, make output consistent.
> 3. **Move #3: Build the email nurture spine** — capture and warm the audience the content earns.
> 4. **Move #4: Test ONE paid channel** — only after warm assets convert.
> 5. **Move #5: Add a referral loop** — compounds the now-warm base.
>
> **Each move ships with a copy-paste, tool-agnostic workflow.** Excerpt from Move #1's workflow: *[[WORKFLOW-EXCERPT — TODO (human): paste 4–6 real lines from the actual Reactivation workflow once authored, so the reader sees the executable artifact, not a teaser.]]*

**Why this closes the "is it just ChatGPT dressed up?" objection:** the demonstrated output is a *prioritized, justified sequence with a stated ordering logic* — the one thing a generic prompt pile cannot produce. Add an FAQ answer mirroring this: "It's not a prompt pack. A prompt gives you output; the Engine gives you the **order and the reasoning** — which move, why it's first, and what 'done' looks like — then the workflow to run it."

**Integrity note:** the numbers in the sample (subscriber counts etc.) are placeholders inside an example and must read as hypothetical. Keep the "illustrative example — not a customer result" label visible. Do not relabel this as a case study.

---

### G6 — Fractional-CMO equivalence overclaim + unverified $5K–$22K anchor → Resolution

**Decision (two explicit changes to the artifact):**

**1. Drop the equivalence claim.** Remove any phrasing that a $97 static product delivers "the judgment a fractional CMO sells for thousands a month." It is apples-to-oranges (a CMO adds ongoing accountability, customization, and execution the Engine does not). Replace with an honest scope statement:

> The Engine does the part you can productize: **the sequencing decision** — which move, in what order, with the workflow to run it. It does **not** sit in your meetings, hold you accountable, or execute for you. Want that? That's what the Command Room™ (ongoing) and the Done-For-You Install are for. The $97 buys the judgment layer, not a human on retainer.

This keeps the ladder coherent (it routes the "I want a human" buyer up to the $497/mo and DFY tiers rather than overpromising at $97).

**2. Fix the unverified anchor.** The "$5,000–$22,000/mo" fractional-CMO/agency figure in Section 2 has no producing task and is flagged for re-verification. Until sourced, it must not ship as a hard number.
- **Interim copy (changes Section 2):** replace the specific range with the structural, defensible point — agencies and fractional CMOs "cost many multiples of this every month, on multi-month commitments, and usually leave you to execute." No dollar figure ships unverified.
- **TODO (human):** the competitor-cost analysis (already TODO in offer doc) must produce a **real, sourced range with citation** before any version reuses a numeric anchor → `[[CMO-COST-RANGE + SOURCE — TODO (human)]]`. When sourced, the number may return; until then, the qualitative framing stands. Do not re-insert "$5K–$22K" from memory.
