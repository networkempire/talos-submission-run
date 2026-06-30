gaps:
  - lens: Pre-mortem
    missing: No P.S. block anywhere on the page
    severity: medium
    confidence: high
    rationale: >
      Disaster path — the page underperforms because the highest-read element on a long sales
      page (the P.S.) is absent. The SOP explicitly requires "a P.S. that restates the promise,"
      and scanners who skip to the bottom never get a final compressed pitch + CTA. The final CTA
      section restates the promise but is not formatted as a P.S. and lacks the urgency/offer
      compression a P.S. carries.

  - lens: Pre-mortem
    missing: No genuine urgency or scarcity element, and no founding-member/pricing-ramp deadline surfaced on the page
    severity: high
    confidence: high
    rationale: >
      Disaster path — launch converts poorly because nothing compels action NOW; readers bookmark
      and never return. The SOP requires "genuine urgency or scarcity (real, never invented)," and
      the offer doc references a founding-member pre-sale and a pricing ramp (G17). The page surfaces
      zero real urgency (no founding-member cap, no price-increase date, no cohort close). Without it
      the entire page leans on logic with no reason to buy today. This is the classic post-mortem
      "everything was great but conversions died" cause.

  - lens: Pre-mortem
    missing: No authority / founder story section
    severity: medium
    confidence: high
    rationale: >
      Disaster path — a proof-light, testimonial-free page that ALSO omits any authority/founder
      story has no trust anchor at all. The SOP lists "Authority / founder story" as a required
      component. With social proof deliberately suppressed at launch (Section 6), founder authority
      is the only remaining credibility lever — and it is entirely absent. A burned-before buyer
      sees a new system with no testimonials AND no human/credentials behind it, and bounces.

  - lens: Pre-mortem
    missing: Missing the required "results-may-differ" disclaimer on the live page
    severity: high
    confidence: medium
    rationale: >
      Disaster path — legal/compliance exposure or platform (ad account / payment processor)
      shutdown because the offer doc flags a REQUIRED outcome-is-user-specific disclaimer, but no
      disclaimer text appears anywhere in the page copy. An AI-marketing OS sold to businesses with
      implied result claims, shipped without the mandated disclaimer, is a known catastrophic
      failure mode (chargebacks, ad-platform bans, refund waves). Confidence medium only because it
      may be intended for a footer not shown in the truncated draft — flag to human to verify.

  - lens: Pre-mortem
    missing: FAQ contains only 6 questions; SOP requires 8–10
    severity: medium
    confidence: high
    rationale: >
      Disaster path — unhandled objections silently kill conversions. The SOP mandates 8–10 FAQ
      entries; the draft ships 6. Likely-missing objections include refund mechanics/timing,
      "what exactly do I receive and in what format," "how is this different from the $27 Starter
      I might have already bought," data/privacy of business inputs entered, and "what if I'm not
      already running a business." Each unaddressed objection is a leak the post-mortem traces back to.

  - lens: Pre-mortem
    missing: No explicit guarantee terms/conditions beyond "email us" (mechanism, timing, conditions, who pays)
    severity: medium
    confidence: medium
    rationale: >
      Disaster path — refund disputes, chargebacks, and trust erosion because the 30-day guarantee
      is asserted repeatedly but never specified. The offer doc references specific guarantee terms
      that must be used exactly; the page says "email us and we'll refund you" with no stated
      conditions, refund window mechanics, or what (if anything) the buyer keeps. Vague guarantees
      both fail to reverse risk for the buyer AND expose the seller to dispute volume.

  - lens: Pre-mortem
    missing: No defined success metric / KPI or measurement instrumentation for the launch
    severity: medium
    confidence: medium
    rationale: >
      Disaster path — the page goes live, results are mediocre, and nobody can diagnose why because
      no conversion targets, quiz-completion, quiz→$27, or $27→$97 ladder-progression metrics or
      tracking were defined. Without instrumentation the headline A/B test variants listed cannot
      actually be evaluated, and the "founding-member pre-sale must collect real dollars" gate (G17)
      cannot be measured against a threshold. A launch you can't measure is a launch you can't save.

  - lens: Pre-mortem
    missing: Value stack on the page shows no dollar values; perceived-value anchoring is incomplete
    severity: medium
    confidence: high
    rationale: >
      Disaster path — the $97 reads as a flat price rather than a discount against a stacked value,
      undercutting the Hormozi value-equation the offer is explicitly built on. The offer doc marks
      every component value as "TODO (human)" and the page ships with NO per-component or total
      stacked value, leaning solely on the fractional-CMO anchor. If the value stack isn't filled in
      before launch, the core persuasion mechanic (stack value >> price) never fires.

  - lens: Pre-mortem
    missing: Bonuses are referenced in the offer architecture but absent from the sales page
    severity: low
    confidence: medium
    rationale: >
      Disaster path — conversions suffer because the offer doc defines named, keepable bonuses
      (e.g., the Interpretation Guide presented as a bonus) as a deliberate value-stacking lever,
      but the page folds them into the plain feature table with no "bonus" framing or values.
      Bonuses unframed as bonuses lose their persuasive lift. Low severity because the assets do
      appear as features; the loss is persuasion efficiency, not a missing deliverable.

note: >
  Findings assume the truncated tail (after Headline Alternatives) does not contain a P.S.,
  disclaimer footer, urgency block, or founder section. The disclaimer, urgency, and P.S. gaps
  in particular should be re-verified against the full draft before acting.